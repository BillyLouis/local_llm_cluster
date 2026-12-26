# local_llm_cluster
Implementation and configuration of local LLM using Ollama and Cluster of 4 PCs [ and maybe scaling to 16 PCs and 32 PCs ].
For LLM Distributed inference over the network.
![alt text](Images/Screenshot_20261224_192554_llamacpp_broswer_qwen2.png)
![alt text](Images/Screenshot_20261224_195544_RPC_llamacpp_asAClusterof4.png)

## #########################
# Dont forget to always run:
- rpc-server inside ~/llama.cpp folder on node 2,3 and 4
- The model itself inside the folder ~/models on node 1
![alt text](Images/Screenshot_20261226_140142_RunRPCinside_llamacpp.png)


## ######################  
## COMPONENTS:
- [x] 4 Computers ai_machine(HEAD) & ai_node1 to ai_node(n):
(3 PC and a supermicro server) and each has:
  - 1 Mellanox MCX354A-FCBT CX354A ConnectX-3 VPI
  - 1 Nvidia Quadro P6000 with 24GB VRAM
  - 128 GB Memory
  - 1 Intel Xeon E5-2690 v4 Tetradeca-core (14 Core), Socket R3 (LGA2011-3)
        Note that the server has a dual socket, Hence, 2X Intel Xeon E5-2690 v4 Tetradeca-core (28 Core)
- [x] Networking:
  - 1 Cisco Switch: CISCO NEXUS 3172PQ with 40Gbps & 56 Gbps
  - 1 Cisco Router: ISR 1100 Series
  - 1 Internal network Router (as Local Enterprise ISP): Asus RT-AX1800S V2
  - 1 Main router: Cox Panoramic(Internet Provider)
  - 8 QSFP40GPC05M MSA Compliant QSFP+ Direct-Attach Twinax Cable - 0.5 m (1.6 ft) - 40 GbE
- [x] AMP up Powerlines:
  - [x] Install Subpanel in Garage
  - [x] Run 20 AWG wires from Subpanel to Home Office
  - [x] Powerup all components: 4 outlets with 20 AMP each

## ######################  
# CONFIGURATION:
## Software implementation & configuration
- [x] Install Ubuntu 22.04 on each machine
- [x] Downloand and configure Drivers for the Mellanox ConnectX-3 cards
- [x] Establish network connection between all PCs at 40Gbps & enable routing for internet connection  
- [x] Ollama Setup on all machines
- [x] Launch Ollama on one machine
- [x] Test Run LLMs of 26B parameters and less on one PC
- [x] Launch Ollama on all machines (Feature removed and replaced with llama.cpp)
- [x] Test Run LLMs on all machines separately
- [x] Launch Ray Across All Nodes (Replaced with llama.cpp [RPC])
- [x] Launch llama.cpp [RPC] Across All Nodes
- [ ] Start vLLM with Tensor Parallelism (ommit for llama.cpp [no use of Python, only C/C++])
- [x] Run LLM distributed Inference over the network on all machine **ACTING** as one PC 
- [ ] Start simple (hello_world) CUDA/C/C++ programming to run in parallel on all 4 nodes
- [ ] Fine Tuning the model
- [ ] Add plugging and agents for the lottery project (https://github.com/BillyLouis/lottery2026)


## Hardware implementation & configuration
- Internal Router ASUS RT-AX1800S configuration:
  - [x] Change default getaway from 192.168.x.x to enterprise IP 10.xx.xx.xx
  - [x] Enable DHCP and VPN connection

- ISR Router configuration:
  - [x] Update software and licenses
  - [x] Configure out port for QSFP 40Gbps connection  & internet connection (routing) to Cisco Switch


- CISCO NEXUS 3172PQ configuration:
  - [x] Update software and licenses
  - [x] Configure 4 QSFP ports & Routing for the computers




## ######################
# Detail Configuration:
Network: [network_config.md](network/network_config.md)  
Clusters: [cluster_config.md](network/cluster_config.md)

####
####


💠 Working progress ...




## Authors
- [Billy Louis](): ROCE - Local Large Language Model Cluster.


## Badges
Hardware Team: [EULA.com](https://www.icertis.com/contracting-basics/the-importance-of-the-end-user-license-agreement/)

[![EULA License](https://img.shields.io/badge/License-EULA-red.svg)](https://choosealicense.com/licenses/eula/)
