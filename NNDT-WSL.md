# NNDT on Windows with WSL

I. [Requirements](#i-requirements)

II. [Basic installation](#ii-basic-installation)

  1. [Ubuntu installation](#1-ubuntu-installation)
  2. [Python requirements.txt installation](#2-python-requirementstxt-installation)

III. [Installation of GPU version (optional)](#iii-installation-of-gpu-version-optional)
  
  3. [CUDA installation](#3-cuda-installation)
  4. [cuDNN installation](#4-cudnn-installation)
  5. [Jax GPU installation](#5-jax-gpu-installation)

IV. [Check with tests](#iv-check-with-tests)

## I. Requirements

* Windows 10 version 2004 and higher (Build 19041 and higher) or Windows 11 for WSL. [Source](https://learn.microsoft.com/en-us/windows/wsl/install)
* Windows 11 or Windows 10, version 21H2 for GPU version. [Source](https://learn.microsoft.com/en-us/windows/ai/directml/gpu-cuda-in-wsl)

## II. Basic installation

### 1. Ubuntu installation

* WSL should be enabled in Windows. If it's not, use [this guide](https://learn.microsoft.com/en-us/windows/wsl/install)
* You may skip this step if "Ubuntu" distribution is already installed on your WSL and already set as default distribution. It can be checked with `wsl -l` command
1. Open Windows `cmd`
2. `wsl --install -d Ubuntu`
3. `wsl -s Ubuntu`

### 2. Python requirements.txt installation

1. Open Windows `cmd` in nndt folder and then use `wsl` command to enter WSL
2. `sudo apt-get update`
3. `sudo apt install python3-pip`
4. `pip install -r requirements.txt`

* This error may occur but the next command should fix it
```
ERROR: importlib-resources 5.10.0 has requirement zipp>=3.1.0; python_version < "3.10", but you'll have zipp 1.0.0 which is incompatible.
```

5. `pip install --upgrade zipp`

## III. Installation of GPU version (optional)

### 3. CUDA installation

[Source](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#wsl-installation)

1. `sudo apt-key del 7fa2af80`
2. `wget https://developer.download.nvidia.com/compute/cuda/repos/wsl-ubuntu/x86_64/cuda-keyring_1.0-1_all.deb`
3. `sudo dpkg -i cuda-keyring_1.0-1_all.deb`
4. `sudo apt-get update`
5. `sudo apt-get install cuda`

### 4. cuDNN installation

[Source](https://docs.nvidia.com/deeplearning/cudnn/install-guide/index.html#package-manager-ubuntu-install)

* Ubuntu version: "ubuntu2004"
1. `wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/cuda-ubuntu2004.pin`
2. `sudo mv cuda-ubuntu2004.pin /etc/apt/preferences.d/cuda-repository-pin-600`
3. `sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/3bf863cc.pub`
4. `sudo add-apt-repository "deb https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/ /"`
5. `sudo apt-get update`

* cuDNN version: "8.6.0.*"
* CUDA version: "cuda11.8
6. `sudo apt-get install libcudnn8=8.6.0.*-1+cuda11.8`
7. `sudo apt-get install libcudnn8-dev=8.6.0.*-1+cuda11.8`

### 5. Jax GPU installation

[Source](https://github.com/google/jax#pip-installation-gpu-cuda)

1. `pip install --upgrade pip`
2. `pip install --upgrade "jax[cuda]" -f https://storage.googleapis.com/jax-releases/jax_cuda_releases.html`

## IV. Check with tests

1. `python3 -m unittest discover tests`
* Result should be "OK" for all tests completed successfully