# All software implememtation to run llama.cpp 


## ######################################################################
### Step 1: Verify nvcc & Install Build Tools (Run in All 4 Terminals)
#### Run this in all 4 terminals (ai_node1 through ai_node4):
```shell
sudo apt update && sudo apt install -y build-essential cmake git libcurl4-openssl-dev
nvcc --version

# If nvcc command not found, do the followings: (For machine Running CUDA 13.0 Driver 580)
nvidia-smi | head -n 4
ls -d /usr/local/cuda* 2>/dev/null || echo "No CUDA toolkit installed yet"

# Add CUDA 12.8 to PATH and Verify Both nvcc and Driver 580.196.07
cd /tmp
rm -f index.html cuda-keyring_1.1-1_all.deb
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt update
sudo apt install -y cuda-toolkit-12-8

echo 'export PATH=/usr/local/cuda-12.8/bin:$PATH' >> ~/.bashrc
echo 'export LD_LIBRARY_PATH=/usr/local/cuda-12.8/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc
source ~/.bashrc

nvcc --version
nvidia-smi | head -n 4

```
#### 
#### Step2: Install llama.cpp on all nodes:
```shell
cd ~
rm -rf github.com* llama.cpp
git clone "$(printf 'https://%s/%s/%s' 'github.com' 'ggml-org' 'llama.cpp.git')"
cd llama.cpp
cmake -B build \
  -DGGML_CUDA=ON \
  -DGGML_RPC=ON \
  -DCMAKE_CUDA_ARCHITECTURES="60;61" \
  -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release -j $(nproc)


# in   -DCMAKE_CUDA_ARCHITECTURES="60;61" \
# 60 & 61 because of 2 different cards with different architecture:
# Nvidia Quadro P6000 24GB VRAM & Tesla P100 12GB VRAM.

```
####
#### Step3A: Test a 32GB model like Gwen 32B on only one machine:
#### NODE 1: Run on ai_node1 Only (Single-Node Test)
```shell
mkdir -p ~/models && cd ~/models
wget -c "$(printf 'https://%s/%s/%s/%s/%s/%s' 'huggingface.co' 'bartowski' 'Qwen2.5-32B-Instruct-GGUF' 'resolve' 'main' 'Qwen2.5-32B-Instruct-Q4_K_M.gguf')"


# After llama.cpp is installed on all machines - test LLM model on machine 1 on (Upper left corner):
```
![alt text](images/Screenshot_20261224_182115_Running_on_node1_only_llamacpp.png)


![alt text](images/Screenshot_20261224_185704_llamacpp_on_ai_node1.png)


####
#### Step3B: Single-Node Test in the browser:
```shell
~/llama.cpp/build/bin/llama-server \
  -m ~/models/Qwen2.5-32B-Instruct-Q4_K_M.gguf \
  -ngl 999 \
  -c 4096 \
  --host 0.0.0.0 \
  --port 8080

# In any browser launch:
localhost:8080/  
```
![alt text](images/Screenshot_20261224_192554_llamacpp_broswer_qwen2.png)
  

## ########################################################################
#### Step4: Test a 32GB model like the Gwen 32 on all 4 machines:
#### NODE 1,2,3 and 4: Run on ai_node1, ai_node2, ai_node3 & ai_node4 (5-Node Test)
#### 5 GPUs (108 GB VRAM)
```shell
### Start RPC Server on all the children nodes (node 2,3 and 4)
# Terminal 2 (ai_node2):
~/llama.cpp/build/bin/rpc-server -H 10.100.0.12 -p 50052
# or(better):
~/llama.cpp/build/bin/ggml-rpc-server -H 10.100.0.12 -p 50052


# Terminal 3 (ai_node3):
~/llama.cpp/build/bin/rpc-server -H 10.100.0.13 -p 50052
# or(better):
~/llama.cpp/build/bin/ggml-rpc-server -H 10.100.0.13 -p 50052

# Terminal 4 (ai_node4):
~/llama.cpp/build/bin/rpc-server -H 10.100.0.14 -p 50052
# or(better):
~/llama.cpp/build/bin/ggml-rpc-server -H 10.100.0.14 -p 50052

# Launch the coordinator in Terminal 1 (ai_node1)
~/llama.cpp/build/bin/llama-cli \
  -m ~/models/Qwen2.5-32B-Instruct-Q4_K_M.gguf \
  --rpc 10.100.0.12:50052,10.100.0.13:50052,10.100.0.14:50052 \
  -ngl 999 \
  --tensor-split 24,24,24,24,12 \
  -c 8192


# Note: To stop the cluster run: press Ctrl + C in Terminal 1 to stop llama-cli,
# and press Ctrl + C in Terminals 2–4 whenever you want to shut down the RPC workers.


# Below is the speed on 1 machine: 139 tk/s prompt and 12 tk/s generation
```
![alt text](images/Screenshot_20261224_190335_at139.6t_per_sec.png)

# Image below shows all 4 clusters running:
```shell
### To do:
- Load a bigger model like Qwen 70B Q8_0 or Q6_k
- load other bigger model like lama3, DeepSeek , among others.
- Token speed drops from 136 to 42 (Need to fix this ...) 
- Fine tune for machine learning {SVM} and Advanced Math.
- Pluging Cuda/C/C++ code for parallel program and induce code from the lottery_Project: "https://github.com/BillyLouis/lottery2026"
```
![alt text](images/Screenshot_20261224_195544_RPC_llamacpp_asAClusterof4.png)





#### In the browser:
```shell
# Start RPC Server on all the children nodes (node 2,3 and 4)
# Launch the coordinator in Terminal 1 (ai_node1)
~/llama.cpp/build/bin/llama-server \
  -m ~/models/Qwen2.5-32B-Instruct-Q4_K_M.gguf \
  --rpc 10.100.0.12:50052,10.100.0.13:50052,10.100.0.14:50052 \
  -ngl 999 \
  --tensor-split 24,24,24,24,12 \
  -c 8192 \
  --host 0.0.0.0 \
  --port 8080

# Open the browser and type:
localhost:8080

```
![alt text](images/Screenshot_20261225_131831_inTheBrowser_4NodesCluster.png)

![alt text](images/Screenshot_20261225_132410_ContextNumber2.png)


## ########################################
# Switching to Bigger Models (70B or more):
```shell
# Qwen3-Coder-Next (80B MoE) & Qwen 2.5 Coder 72B
# Download (on ai_node1 only):
mkdir -p ~/models && cd ~/models
wget -c "$(printf 'https://%s/%s/%s/%s/%s/%s' 'huggingface.co' 'unsloth' 'Qwen3-Coder-Next-GGUF' 'resolve' 'main' 'Qwen3-Coder-Next-UD-Q4_K_XL.gguf')"

# Run in Terminal (llama-cli):
~/llama.cpp/build/bin/llama-cli -m ~/models/Qwen3-Coder-Next-UD-Q4_K_XL.gguf --rpc 10.100.0.12:50052,10.100.0.13:50052,10.100.0.14:50052 -ngl 999 --tensor-split 24,24,24,24,12 -c 16384 --temp 1.0 --top-p 0.95 --min-p 0.01 --top-k 40

# Run in Browser (llama-server): using localhost:8080
~/llama.cpp/build/bin/llama-server -m ~/models/Qwen3-Coder-Next-UD-Q4_K_XL.gguf --rpc 10.100.0.12:50052,10.100.0.13:50052,10.100.0.14:50052 -ngl 999 --tensor-split 24,24,24,24,12 -c 16384 --temp 1.0 --top-p 0.95 --min-p 0.01 --top-k 40 --host 0.0.0.0 --port 8080
------------------------------------------------------------------------------------------  

# Llama 3.3 70B Instruct (Q4_K_M, ~42.5 GB)
mkdir -p ~/models && cd ~/models
wget -c "$(printf 'https://%s/%s/%s/%s/%s/%s' 'huggingface.co' 'bartowski' 'Llama-3.3-70B-Instruct-GGUF' 'resolve' 'main' 'Llama-3.3-70B-Instruct-Q4_K_M.gguf')"


# Run in Terminal (llama-cli):
~/llama.cpp/build/bin/llama-cli -m ~/models/Llama-3.3-70B-Instruct-Q4_K_M.gguf --rpc 10.100.0.12:50052,10.100.0.13:50052,10.100.0.14:50052 -ngl 999 --tensor-split 24,24,24,24,12 -c 8192

# Run in Browser (llama-server): using localhost:8080
~/llama.cpp/build/bin/llama-server -m ~/models/Llama-3.3-70B-Instruct-Q4_K_M.gguf --rpc 10.100.0.12:50052,10.100.0.13:50052,10.100.0.14:50052 -ngl 999 --tensor-split 24,24,24,24,12 -c 8192 --host 0.0.0.0 --port 8080
-------------------------------------------------------------------------------------------

# gpt-oss-120b:
# (File size: ~63 GB — 2-part split GGUF from unsloth/gpt-oss-120b-GGUF;
# point llama.cpp to 00001-of-00002.gguf and it automatically loads part 2)
# Download on ai_node1:
mkdir -p ~/models && cd ~/models
wget -c "$(printf 'https://%s/%s/%s/%s/%s/%s/%s' 'huggingface.co' 'unsloth' 'gpt-oss-120b-GGUF' 'resolve' 'main' 'UD-Q4_K_XL' 'gpt-oss-120b-UD-Q4_K_XL-00001-of-00002.gguf')"
wget -c "$(printf 'https://%s/%s/%s/%s/%s/%s/%s' 'huggingface.co' 'unsloth' 'gpt-oss-120b-GGUF' 'resolve' 'main' 'UD-Q4_K_XL' 'gpt-oss-120b-UD-Q4_K_XL-00002-of-00002.gguf')"

# Run in Terminal (llama-cli):(Ommit Tesla P100)
~/llama.cpp/build/bin/llama-cli -m ~/models/gpt-oss-120b-UD-Q4_K_XL-00001-of-00002.gguf --rpc 10.100.0.12:50052,10.100.0.13:50052,10.100.0.14:50052 --device CUDA0,RPC0,RPC1,RPC3 -ngl 999 --tensor-split 24,24,24,24 -c 8192

# Run in Browser (llama-server): using localhost:8080 (Broken for Tesla P100 us 0 insted of 6)
~/llama.cpp/build/bin/llama-server -m ~/models/gpt-oss-120b-UD-Q4_K_XL-00001-of-00002.gguf --rpc 10.100.0.12:50052,10.100.0.13:50052,10.100.0.14:50052 -ngl 999 --tensor-split 24,24,24,6,24 -c 8192 --host 0.0.0.0 --port 8080
# Using 0 instead of 6: --tensor-split 24,24,24,0,24
~/llama.cpp/build/bin/llama-server -m ~/models/gpt-oss-120b-UD-Q4_K_XL-00001-of-00002.gguf --rpc 10.100.0.12:50052,10.100.0.13:50052,10.100.0.14:50052 -ngl 999 --tensor-split 24,24,24,0,24 -c 8192 --host 0.0.0.0 --port 8080
# Best: (Based on the list-devices below)
~/llama.cpp/build/bin/llama-server -m ~/models/gpt-oss-120b-UD-Q4_K_XL-00001-of-00002.gguf --rpc 10.100.0.12:50052,10.100.0.13:50052,10.100.0.14:50052 --device CUDA0,RPC0,RPC1,RPC3 -ngl 999 --tensor-split 24,24,24,24 -c 8192 --host 0.0.0.0 --port 8080


### List devices from ai_node1:
ai_node1@ai-node1:~/models$ ~/llama.cpp/build/bin/llama-server --rpc 10.100.0.12:50052,10.100.0.13:50052,10.100.0.14:50052 --list-devices

OUTPUT:
Available devices:
  CUDA0: Quadro P6000 (24428 MiB, 23824 MiB free)
  RPC0: 10.100.0.12:50052 (24434 MiB, 24088 MiB free)
  RPC1: 10.100.0.13:50052 (24434 MiB, 24088 MiB free)
  RPC2: 10.100.0.14:50052 (12186 MiB, 11430 MiB free)
  RPC3: 10.100.0.14:50052 (24436 MiB, 24247 MiB free)

-------------------------------------------------------------------------------------------


# DeepSeek-R1-Distill-Llama-70B (Q4_K_M, ~42.5 GB)
# Download on ai_node1:
mkdir -p ~/models && cd ~/models
wget -c "$(printf 'https://%s/%s/%s/%s/%s/%s' 'huggingface.co' 'bartowski' 'DeepSeek-R1-Distill-Llama-70B-GGUF' 'resolve' 'main' 'DeepSeek-R1-Distill-Llama-70B-Q4_K_M.gguf')"

# Run in Terminal (llama-cli):
~/llama.cpp/build/bin/llama-cli -m ~/models/DeepSeek-R1-Distill-Llama-70B-Q4_K_M.gguf --rpc 10.100.0.12:50052,10.100.0.13:50052,10.100.0.14:50052 -ngl 999 --tensor-split 24,24,24,24,12 -c 8192

# Run in Browser (llama-server): using localhost:8080
~/llama.cpp/build/bin/llama-server -m ~/models/DeepSeek-R1-Distill-Llama-70B-Q4_K_M.gguf --rpc 10.100.0.12:50052,10.100.0.13:50052,10.100.0.14:50052 -ngl 999 --tensor-split 24,24,24,24,12 -c 8192 --host 0.0.0.0 --port 8080

-------------------------------------------------------------------------------------------

# NVIDIA Nemotron 3 Super 120B (UD-Q4_K_M, ~82.5 GB — 3 Shards)
# Download on ai_node1:
mkdir -p ~/models && cd ~/models
wget -c "$(printf 'https://%s/%s/%s/%s/%s/%s/%s' 'huggingface.co' 'unsloth' 'NVIDIA-Nemotron-3-Super-120B-A12B-GGUF' 'resolve' 'main' 'UD-Q4_K_M' 'NVIDIA-Nemotron-3-Super-120B-A12B-UD-Q4_K_M-00001-of-00003.gguf')"
wget -c "$(printf 'https://%s/%s/%s/%s/%s/%s/%s' 'huggingface.co' 'unsloth' 'NVIDIA-Nemotron-3-Super-120B-A12B-GGUF' 'resolve' 'main' 'UD-Q4_K_M' 'NVIDIA-Nemotron-3-Super-120B-A12B-UD-Q4_K_M-00002-of-00003.gguf')"
wget -c "$(printf 'https://%s/%s/%s/%s/%s/%s/%s' 'huggingface.co' 'unsloth' 'NVIDIA-Nemotron-3-Super-120B-A12B-GGUF' 'resolve' 'main' 'UD-Q4_K_M' 'NVIDIA-Nemotron-3-Super-120B-A12B-UD-Q4_K_M-00003-of-00003.gguf')"

# Run in Terminal (llama-cli):
~/llama.cpp/build/bin/llama-cli -m ~/models/NVIDIA-Nemotron-3-Super-120B-A12B-UD-Q4_K_M-00001-of-00003.gguf --rpc 10.100.0.12:50052,10.100.0.13:50052,10.100.0.14:50052 --device CUDA0,RPC0,RPC1,RPC3 -ngl 999 --tensor-split 24,24,24,24 -c 8192

# Run in Browser (llama-server): using localhost:8080
~/llama.cpp/build/bin/llama-server -m ~/models/NVIDIA-Nemotron-3-Super-120B-A12B-UD-Q4_K_M-00001-of-00003.gguf --rpc 10.100.0.12:50052,10.100.0.13:50052,10.100.0.14:50052 --device CUDA0,RPC0,RPC1,RPC3 -ngl 999 --tensor-split 24,24,24,24 -c 8192 --host 0.0.0.0 --port 8080

-------------------------------------------------------------------------------------------


# Devstral 2 123B (Q4_K_M, ~74.9 GB — 2 Shards)
# Download on ai_node1:
mkdir -p ~/models && cd ~/models
wget -c "$(printf 'https://%s/%s/%s/%s/%s/%s/%s' 'huggingface.co' 'unsloth' 'Devstral-2-123B-Instruct-2512-GGUF' 'resolve' 'main' 'Q4_K_M' 'Devstral-2-123B-Instruct-2512-Q4_K_M-00001-of-00002.gguf')"
wget -c "$(printf 'https://%s/%s/%s/%s/%s/%s/%s' 'huggingface.co' 'unsloth' 'Devstral-2-123B-Instruct-2512-GGUF' 'resolve' 'main' 'Q4_K_M' 'Devstral-2-123B-Instruct-2512-Q4_K_M-00002-of-00002.gguf')"

# Run in Terminal (llama-cli):
~/llama.cpp/build/bin/llama-cli -m ~/models/Devstral-2-123B-Instruct-2512-Q4_K_M-00001-of-00002.gguf --rpc 10.100.0.12:50052,10.100.0.13:50052,10.100.0.14:50052 -ngl 999 --tensor-split 24,24,24,24,12 -c 8192

# Run in Browser (llama-server): using localhost:8080
~/llama.cpp/build/bin/llama-server -m ~/models/Devstral-2-123B-Instruct-2512-Q4_K_M-00001-of-00002.gguf --rpc 10.100.0.12:50052,10.100.0.13:50052,10.100.0.14:50052 -ngl 999 --tensor-split 24,24,24,24,12 -c 8192 --host 0.0.0.0 --port 8080






```  



## ########################
# Other Interesting Models:
```text
1. Best Speed + Intelligence (gpt-oss-120b or NVIDIA Nemotron 3 Super 120B at Q4_K_M): Uses ~60 GB of the 108 GB VRAM and only activates 5B–12B parameters per token, giving  much faster tok/s than a dense 70B model.

2. Best Dense All-Rounder (Qwen 2.5 72B Instruct or Llama 3.3 70B Instruct at Q6_K or Q4_K_M): Fits comfortably inside 42–60 GB VRAM with massive room for long context windows.

3. Best Pure Coding & Math (Qwen3-Coder-Next 80B or DeepSeek-R1-Distill-Llama-70B at Q6_K): Ideal for C++11, CUDA, and eigenvalue/FFT algorithm analysis.
```
![alt text](images/Screenshot_20261225_134255_Models1.png)
![alt text](images/Screenshot_20261225_134255_Models2.png)
![alt text](images/Screenshot_20261225_134255_Models3.png)
![alt text](images/Screenshot_20261225_134255_Models4.png)




## #####
## TO DO
```shell
* Increase speed:
- Immediate Flag Optimizations (Boosts Prefill 2x–3x & Decode ~30–50%)
- Speculative Decoding (The Only Way to 2.5x–3x Decode Speed on Dense 70B)
- Eliminate Network Jitter: OS & 40GbE RoCE Network Tuning (Run on All 4 Nodes)
- Network and machines hardening

```

## ##########
## Authors
- [Billy Louis](): ROCE - Local Large Language Model Cluster.


## Badges
Hardware Team: [EULA.com](https://www.icertis.com/contracting-basics/the-importance-of-the-end-user-license-agreement/)

[![EULA License](https://img.shields.io/badge/License-EULA-red.svg)](https://choosealicense.com/licenses/eula/)
