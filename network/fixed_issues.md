## RoCE Cluster Network (MTU 9000) & SSH Troubleshooting Log
![alt text](images/Screenshot_20261224_153255_All_4_noeds_nvidia_smi.png)
### 1. Network Topology & Architecture Summary
- **Management / Update Network (VLAN 50 — `10.10.50.0/24`, 1 GbE):** Connected via Cisco ISR (`10.39.8.3`) for OS updates (`apt`), model downloads, and general internet traffic.
- **Dedicated RoCE Fabric (VLAN 100 — `10.100.0.0/24`, 40 GbE):** Air-gapped Layer-2 fabric on Cisco Nexus 3172PQ (`mgmt0: 10.39.8.4`) connecting Mellanox ConnectX-3 NICs across all 4 LLM nodes:
  - `ai_node1` (`10.100.0.11`) — Tower, NVIDIA Quadro P6000 (24 GB VRAM)
  - `ai_node2` (`10.100.0.12`) — Tower, NVIDIA Quadro P6000 (24 GB VRAM)
  - `ai_node3` (`10.100.0.13`) — Tower, NVIDIA Quadro P6000 (24 GB VRAM)
  - `ai_node4` (`10.100.0.14`) — Supermicro 1U Server (`PDB-PT118-DGH`), NVIDIA Quadro P6000 (24 GB VRAM) + NVIDIA Tesla P100 (12 GB VRAM)
- **Active Switch Ports on Cisco Nexus 3172PQ:** `Eth1/51` through `Eth1/54` (`up`, VLAN `100`, `40G`).

---

### 2. Issue 1: Inbound SSH Failure to `ai_node4` (`10.100.0.14`)

#### Symptom
- `ai_node1` could ping `10.100.0.14` and `ai_node4` could initiate outbound SSH connections to `ai_node2` and `ai_node3`, but inbound SSH from `ai_node1` to `ai_node4` dropped immediately during key exchange:
  ```text
  debug1: expecting SSH2_MSG_KEX_ECDH_REPLY
  Connection closed by 10.100.0.14 port 22
  ```

#### Root Cause
- Missing or ungenerated SSH server host keys (`/etc/ssh/ssh_host_*`) on `ai_node4`. Outbound SSH clients do not require server host keys, whereas `sshd` drops inbound sessions at `SSH2_MSG_KEX_ECDH_REPLY` if host keys are absent.

#### Fix (Executed on `ai_node4`)
Regenerate all default SSH server host keys and restart the SSH daemon:
```bash
sudo ssh-keygen -A
sudo systemctl restart ssh
```

---

### 3. Issue 2: Persistent Jumbo Frames (`MTU 9000`) Across Ubuntu Nodes & Cisco Nexus 3172PQ

#### Symptom
- Standard 1500-byte pings (`ping -M do -s 1472`) succeeded across `10.100.0.11–14`, while Don't-Fragment jumbo pings (`ping -M do -s 8972`) suffered 100% packet loss.
- Ubuntu `/etc/netplan/01-network-manager-all.yaml` delegated interface control to `NetworkManager` (`renderer: NetworkManager`), so temporary `ip link set` MTU changes reset to `1500` on reboot.
- On the Cisco Nexus 3172PQ, Layer-2 `switchport` interfaces rejected per-interface `mtu 9216` commands (`% Invalid command`), requiring a global `network-qos` policy.

#### Fix Part A: Cisco Nexus 3172PQ Switch Configuration (`MTU 9216`)
Configure global `system jumbomtu 9216` and apply a `network-qos` policy so Layer-2 switching passes jumbo frames in hardware:
```cisco
configure terminal
system jumbomtu 9216
policy-map type network-qos JUMBO_NQ
  class type network-qos class-default
    mtu 9216
exit
system qos
  service-policy type network-qos JUMBO_NQ
end
copy running-config startup-config
```

**Verification on Nexus 3172PQ:**
*(Note: `show interface ethernet 1/51-54` continues to display `MTU 1500 bytes` on Nexus 3000 Layer-2 ports; verify actual hardware MTU via `show queuing interface`.)*
```cisco
show queuing interface ethernet 1/51 | include "HW MTU"

OUTPUT:
cisconexus# 
cisconexus# show queuing interface ethernet 1/51 | include "HW MTU"
HW MTU of Ethernet1/51 : 9216 bytes
cisconexus# 

```

#### Fix Part B: Persistent `MTU 9000` on Ubuntu 22.04 Nodes via NetworkManager (`nmcli`)
Execute on all 4 nodes (`ai_node1` through `ai_node4`):

1. Identify the active NetworkManager connection name for the `10.100.0.1x` RoCE interface:
   ```bash
   nmcli -t -f NAME,DEVICE,STATE connection show --active
   ```
2. Set `802-3-ethernet.mtu 9000` persistently and bounce the connection (replace `"<CONNECTION_NAME>"` with the exact profile name):
   ```bash
   sudo nmcli connection modify "<CONNECTION_NAME>" 802-3-ethernet.mtu 9000
   sudo nmcli connection up "<CONNECTION_NAME>"
   ```
3. Confirm the interface reports `mtu 9000`:
   ```bash
   ip -br link show | grep 9000
   ```

#### End-to-End Verification (`ai_node1` -> `ai_node2`, `ai_node3`, `ai_node4`)
Run a Don't-Fragment 9000-byte ICMP test (`8972` payload + `28` ICMP/IP headers = `9000` bytes):
```bash
for ip in 10.100.0.12 10.100.0.13 10.100.0.14; do
    ping -M do -s 8972 -c 2 \$ip
done
```
Expected result: `0% packet loss` with ~`0.20–0.25 ms` RTT across all nodes.

---

### 4. Cluster SSH & Security Hardening Reference (Optional / Future Use)

#### A. Passwordless Ed25519 Mesh SSH + `~/.ssh/config` Aliases (Run from `ai_node1`)
```bash
# 1. Generate passwordless cluster keypair on ai_node1
ssh-keygen -t ed25519 -C "roce-llm-cluster" -f ~/.ssh/id_ed25519 -N ""

# 2. Authorize public key on all 4 nodes
for i in 1 2 3 4; do
    ssh-copy-id -i ~/.ssh/id_ed25519.pub ai_node\({i}@10.100.0.1\){i}
done

# 3. Distribute keypair and known_hosts to nodes 2–4 for full mesh access
for i in 2 3 4; do
    scp ~/.ssh/id_ed25519 ~/.ssh/id_ed25519.pub ~/.ssh/known_hosts ai_node\({i}@10.100.0.1\){i}:~/.ssh/
    ssh ai_node\({i}@10.100.0.1\){i} "chmod 700 ~/.ssh && chmod 600 ~/.ssh/id_ed25519 ~/.ssh/authorized_keys"
done

# 4. Create ~/.ssh/config aliases bound to RoCE IPs
cat << 'EOF' > ~/.ssh/config
Host llm01
    HostName 10.100.0.11
    User ai_node1

Host llm02
    HostName 10.100.0.12
    User ai_node2

Host llm03
    HostName 10.100.0.13
    User ai_node3

Host llm04
    HostName 10.100.0.14
    User ai_node4
EOF
chmod 600 ~/.ssh/config

# 5. Sync ~/.ssh/config to nodes 2–4
for i in 2 3 4; do
    scp ~/.ssh/config llm0\${i}:~/.ssh/config
    ssh llm0\${i} "chmod 600 ~/.ssh/config"
done
```

#### B. Restrict `sshd` & Host Firewall (`ufw`) Strictly to RoCE (`10.100.0.0/24`)
*(If keeping password authentication enabled, set `PasswordAuthentication yes` instead of `no`.)*
```bash
# Replace 10.100.0.1x with each node's respective RoCE IP
sudo tee /etc/ssh/sshd_config.d/99-roce-hardening.conf << 'EOF'
ListenAddress 10.100.0.1x
PubkeyAuthentication yes
PasswordAuthentication no
PermitRootLogin no
EOF
sudo sshd -t && sudo systemctl reload ssh

# Enforce UFW firewall allowing SSH (22) and llama.cpp RPC (50052) only on VLAN 100
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 10.100.0.0/24 to any port 22 proto tcp
sudo ufw allow from 10.100.0.0/24 to any port 50052 proto tcp
sudo ufw --force enable
sudo ufw status verbose
```

---

### 5. Hardware & GPU Power Notes (`ai_node4` Supermicro 1U)
- **GPU Power Cable (`PDB-PT118-DGH` -> Quadro P6000):** `PDB-PT118-DGH` uses 8-pin CPU/EPS headers (`GND` on latch side, `+12V` away from latch). Use OEM Supermicro cable **`CBL-PWEX-0694`** (1x 8-pin to 2x `6+2`-pin PCIe) rather than desktop modular PSU cables or straight-through EPS-to-EPS cables.
- **Airflow Clearance:** Quadro P6000 elevated by ~5 mm with side pads to form a central intake channel for the radial blower alongside the passive Tesla P100.
- **Multi-Workload Coexistence (`ai_node4`):** Ollama (`systemd` service) and `llama.cpp` RPC (`port 50052`) have no file or port conflicts; ensure no Ollama model is actively loaded in VRAM (`nvidia-smi` or `sudo systemctl stop ollama`) before starting a full-VRAM 4-node `llama.cpp` session.




### Fixing rpc-server: Unble to launch (because of the path):
```shell
[100%] Built target test-chat
ai_node3@ai-node3:~/llama.cpp$ ~/llama.cpp/build/bin/rpc-server -H 10.100.0.13 -p 50052
-bash: /home/ai_node3/llama.cpp/build/bin/rpc-server: No such file or directory
ai_node3@ai-node3:~/llama.cpp$ 
ai_node3@ai-node3:~/llama.cpp$ 
ai_node3@ai-node3:~/llama.cpp$ find ~/llama.cpp/build -name "rpc-server" 2>/dev/null
ai_node3@ai-node3:~/llama.cpp$ ls -lh ~/llama.cpp/build/bin/*rpc*
-rwxrwxr-x 1 ai_node3 ai_node3 191K Dec 24 16:02 /home/ai_node3/llama.cpp/build/bin/ggml-rpc-server
lrwxrwxrwx 1 ai_node3 ai_node3   16 Dec 24 15:54 /home/ai_node3/llama.cpp/build/bin/libggml-rpc.so -> libggml-rpc.so.1
lrwxrwxrwx 1 ai_node3 ai_node3   20 Dec 24 15:54 /home/ai_node3/llama.cpp/build/bin/libggml-rpc.so.1 -> libggml-rpc.so.1.3.0
-rwxrwxr-x 1 ai_node3 ai_node3 338K Dec 24 15:54 /home/ai_node3/llama.cpp/build/bin/libggml-rpc.so.1.3.0
-rwxrwxr-x 1 ai_node3 ai_node3  21K Dec 24 16:01 /home/ai_node3/llama.cpp/build/bin/test-rpc-multi-server
-rwxrwxr-x 1 ai_node3 ai_node3  16K Dec 24 16:01 /home/ai_node3/llama.cpp/build/bin/test-rpc-unreachable
ai_node3@ai-node3:~/llama.cpp$ 
```
  


```text
It supposed to be:
~/llama.cpp/build/bin/ggml-rpc-server -H 10.100.0.12 -p 50052

and not:
~/llama.cpp/build/bin/rpc-server -H 10.100.0.13 -p 50052

```