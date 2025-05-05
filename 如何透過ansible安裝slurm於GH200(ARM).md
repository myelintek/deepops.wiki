# 安裝Slurm
## 下載deepops
```bash
git clone https://github.com/myelintek/deepops.git
cd deepops/
```

## (Optional) 開啓ssh的password authentication以支援ssh keyless
```bash
# Edit /etc/ssh/sshd_config.d/60-cloudimg-settings.conf
sudo vi /etc/ssh/sshd_config.d/60-cloudimg-settings.conf
# PasswordAuthentication yes

# Restart sshd service
sudo service sshd restart
```

## (Optional) 設定user password
```bash
sudo passwd ubuntu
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
    [HOSTNAME]:
      ansible_host: [HOST_IP]
      ip: [HOST_IP]
      access_ip: [HOST_IP]
      ansible_user: [USERNAME]
      ansible_sudo_pass: [PASSWORD]
      ansible_ssh_private_key_file: [KEY_FULLNAME] #/home/ubuntu/.ssh/id_rsa

slurm-master:
  hosts:
    [HOSTNAME]:
slurm-nfs:
  hosts:
    [HOSTNAME]:
slurm-node:
  hosts:
    [HOSTNAME]:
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

## Slurm使用的PAM library需要指到ARM architecture
```bash
# Edit deepops/roles/slurm/vars/ubuntu.yml
# 將 slurm_pam_lib_dir: /lib/x86_64-linux-gnu/security
# 改為 slurm_pam_lib_dir: /lib/aarch64-linux-gnu/security
```

## 在ARM的機器有些driver需要使用開放版,但nvidia utils未支援開放版,故將其強制改為封閉版
```bash
# Edit deepops/roles/galaxy/nvidia.nvidia_driver/defaults/main.yml
# 將 - "nvidia-utils-{{ nvidia_driver_ubuntu_branch }}{{ nvidia_driver_ubuntu_packages_suffix }}"
# 改為 - "nvidia-utils-{{ nvidia_driver_ubuntu_branch }}-server
```

## 升級Nvidia driver (使用535的server-open版)
```bash
cd deepops
ansible-playbook playbooks/nvidia-software/nvidia-driver.yml -i config/inventory.yaml -e nvidia_driver_ubuntu_branch="535" -e nvidia_driver_ubuntu_packages_suffix="-server-open"
# 完成後會自動重開機
```

## 安裝nhc (Nvidia Health Check)
```bash
ansible-playbook -l slurm-cluster -e '{"slurm_force_rebuild": true}' -i config/inventory.yaml playbooks/slurm-cluster/nhc.yml -e ansible_architecture=arm64
```

## nhc有找不到sshd服務問題,原因未知(但實際sshd服務正常),故先關閉sshd檢查
```bash
# Edit /etc/nhc/nhc.conf 
# 拿掉"   * || check_ps_service -u root -S sshd"
```

## 讓slurm自動偵測到GPU
```bash
sudo mkdir -p /etc/slurm
echo "AutoDetect=nvml" > "/etc/slurm/gres.conf"
```

## 安裝Slurm
```bash
ansible-playbook -l slurm-cluster -e '{"slurm_force_rebuild": true}' -i config/inventory.yaml playbooks/slurm-cluster/slurm.yml -e ansible_architecture=arm64
# 完成後會自動重開機
```

## 開機後node State=UNKNOWN+NOT_RESPONDING,需要重啓slurm相關服務
```bash
sudo service slurmctld restart
sudo service slurmd restart
```

## slurm-addons啓動安裝singularity
```bash
# Edit deepops/config/group_vars/slurm-cluster.yml
# 將 slurm_cluster_install_singularity: no
# 改為 config/group_vars/slurm-cluster.yml: slurm_cluster_install_singularity: yes

ansible-playbook -i config/inventory.yaml playbooks/slurm-addons.yml --become
```

## 關閉prolog script
```bash
vi /etc/slurm/slurm.conf
原本: Prolog=/etc/slurm/prolog.sh
改為: #Prolog=/etc/slurm/prolog.sh

sudo service slurmctld restart
sudo service slurmd restart
sudo scontrol update nodename=slurm state=resume
```