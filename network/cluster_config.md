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


## Authors
- [Billy Louis](): ROCE - Local Large Language Model Cluster.


## Badges
Hardware Team: [EULA.com](https://www.icertis.com/contracting-basics/the-importance-of-the-end-user-license-agreement/)

[![EULA License](https://img.shields.io/badge/License-EULA-red.svg)](https://choosealicense.com/licenses/eula/)
