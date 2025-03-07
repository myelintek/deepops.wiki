# 1. 安裝Slurm
## 環境初始化
```bash
git clone https://github.com/myelintek/deepops.git
cd deepops/
```

## 產生SSH key及處理keyless
```bash
ssh-keygen
ssh-copy-id [host]
```

## 安裝前置需求與建立預設設定檔
```bash
./scripts/setup.sh
```

## 建立inventory
* Add Slurm controller/login host to `slurm-master` group
* Add Slurm worker/compute hosts to the `slurm-node` groups
* Example: config/inventory.yaml
```bash
all:
  hosts:
    node1:
      ansible_host: [HOST_IP]
      ip: [HOST_IP]
      access_ip: [HOST_IP]
      ansible_user: [USERNAME]
      ansible_sudo_pass: [PASSWORD]
      ansible_ssh_private_key_file: [KEY_FULLNAME] #/home/ubuntu/.ssh/id_rsa

slurm-master:
  hosts:
    node1:
slurm-nfs:
  hosts:
    node1:
slurm-node:
  hosts:
    node1:
slurm-cache:
  children:
    slurm-master:
slurm-nfs-client:
  children:
    slurm-node:
slurm-metric:
  children:
    slurm-master:
slurm-login:
  children:
    slurm-master:

slurm-cluster:
  children:
    slurm-master:
    slurm-node:
    slurm-cache:
    slurm-nfs:
    slurm-metric:
    slurm-login:
```

## 透過ansible安裝Nvidia driver
```bash
ansible-playbook -i config/inventory.yaml playbooks/nvidia-software/nvidia-driver.yml -e nvidia_driver_package_state="latest"
# NOTICE: 安裝完driver後會重開機
```
## (Optional) 透過ansible upgrade driver
```bash
# Edit DeepOps configuration, eg:
nvidia_driver_ubuntu_branch: "510"

# Upgrade driver
ansible-playbook playbooks/nvidia-software/nvidia-driver.yml [-l <list-of-nodes>]
```

## 安裝Slurm
```bash
ansible-playbook -l slurm-cluster -e '{"slurm_force_rebuild": true}' -i config/inventory.yaml playbooks/slurm-cluster/slurm.yml

# NOTICE: 安裝完後會重開機,如果re-deploy則不會重開機
```

## 安裝Slurm addons - singularity
```bash
ansible-playbook -i config/inventory.yaml playbooks/slurm-addons.yml --become
```

# 2. 如何使用Slurm
## 將hpc-benchmarks儲存成hpc-benchmarks:25.02.sif.
```bash
cd ~
mkdir nvidia
cd nvidia
sudo singularity pull --docker-login hpc-benchmarks:25.02.sif docker://nvcr.io/nvidia/hpc-benchmarks:25.02
```

## (Optional) 透過singularity運作HPC testing
```bash
singularity run --nv "/home/mlsteam/nvidia/hpc-benchmarks:25.02.sif" env LD_LIBRARY_PATH=/workspace/lib/nvshmem:/workspace/lib/omp:/.singularity.d/libs:${LD_LIBRARY_PATH} /workspace/hpl.sh --dat hpl-linux-x86_64/sample-dat/HPL-1GPU.dat
```

## 建立sbatch要運作的script檔 - hpc-test.sh
```bash
#!/bin/bash
#SBATCH --job-name=hpc-test
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=8

/usr/local/bin/singularity run --nv "/home/mlsteam/nvidia/hpc-benchmarks:25.02.sif" env LD_LIBRARY_PATH=/workspace/lib/nvshmem:/workspace/lib/omp:/.singularity.d/libs:${LD_LIBRARY_PATH} /workspace/hpl.sh --dat /workspace/hpl-linux-x86_64/sample-dat/HPL-1GPU.dat
```
## 透過sbatch運作HPC testing
```bash
sbatch hpc-test.sh
```

# 3. NOTE
## Slurm基本指令說明
```bash
# 查看目前叢集狀態
sinfo

# 查看當前作業排隊狀況
squeue

# 提交批次作業
sbatch [script.sh]

# 直接執行作業
srun --partition=debug --ntasks=4 ./my_program

# 取消某個作業
scancel job_id

# 查詢作業執行紀錄
sacct
```

## 進入hpc-benchmark container的方式
```bash
docker image pull nvcr.io/nvidia/hpc-benchmarks:25.02
docker run -i -t nvcr.io/nvidia/hpc-benchmarks:25.02 /bin/bash

# HPL.dat範例路徑
# ./hpcg-linux-x86_64/sample-dat
# ./hpl-linux-x86_64/sample-dat
```