# HPE ProLiant Gen2 Deployment Guide

## Table of Contents
1. [Initial Setup](#initial-setup)
2. [BIOS Configuration](#bios-configuration)
3. [Operating System Installation](#operating-system-installation)
4. [GPU Driver Installation](#gpu-driver-installation)
5. [AI Framework Setup](#ai-framework-setup)
6. [Network Configuration](#network-configuration)
7. [Monitoring and Management](#monitoring-and-management)
8. [Troubleshooting](#troubleshooting)

## Initial Setup

### Physical Installation
1. Mount server in rack following safety guidelines
2. Connect power cables to redundant power sources
3. Connect network cables (management, data, storage networks)
4. Verify all components are properly seated
5. Power on the system and access iLO interface

### iLO Configuration
1. Access iLO via web browser (default IP from DHCP or static)
2. Change default administrator password
3. Configure network settings:
   ```
   IP Address: <static IP>
   Subnet Mask: <subnet mask>
   Gateway: <gateway IP>
   DNS Servers: <DNS IPs>
   ```
4. Enable virtual media for OS installation
5. Configure remote console settings
6. Update iLO firmware to latest version

## BIOS Configuration

### Access BIOS
- Press F9 during POST to enter System Utilities
- Navigate to System Configuration → BIOS/Platform Configuration

### Recommended Settings for AI Workloads

#### Processor Options
```
Intel Turbo Boost Technology: Enabled
Intel Hyperthreading: Enabled (for training workloads)
Intel VT-x: Enabled (for virtualization)
Intel VT-d: Enabled (for GPU passthrough)
LLC Prefetch: Enabled
DCU Stream Prefetcher: Enabled
```

#### Memory Options
```
Memory Operating Mode: Optimizer Mode (for performance)
NUMA Group Size Optimization: Clustered
Channel Interleaving: Disabled (for NUMA awareness)
```

#### Power Management
```
Power Profile: Maximum Performance
Minimum Processor Idle Power State: No C-States
Collaborative Power Control: Disabled
Energy/Performance Bias: Maximum Performance
```

#### PCIe/GPU Settings
```
PCIe Gen5 Support: Enabled
ASPM (Active State Power Management): Disabled (for GPUs)
SR-IOV: Enabled (if using GPU virtualization)
Above 4GB MMIO BIOS Assignment: Enabled
Maximum PCI Express Payload Size: 256 Bytes
```

#### Boot Options
```
Boot Mode: UEFI
Secure Boot: Enabled
Boot Order:
  1. Hard Drive
  2. Virtual Media
  3. Network Boot
```

### Save and Exit
- Press F10 to save configuration
- Server will reboot with new settings

## Operating System Installation

### Ubuntu 22.04 LTS Server (Recommended for AI)

#### Preparation
1. Download Ubuntu 22.04 LTS Server ISO
2. Mount ISO via iLO Virtual Media
3. Boot from virtual media

#### Installation Steps
1. Select "Install Ubuntu Server"
2. Choose language and keyboard layout
3. Network configuration:
   - Configure management interface with static IP
   - Configure data network interfaces (can be done post-install)
4. Storage configuration:
   - Use entire disk for simple setups
   - Or create custom partition layout:
     ```
     /boot:     1 GB (ext4)
     /boot/efi: 512 MB (FAT32)
     /:         200 GB (ext4)
     /home:     100 GB (ext4)
     /data:     Remaining space (ext4 or xfs)
     swap:      Equal to RAM size (if ≤ 64GB) or 64GB
     ```
5. Create admin user account
6. Enable OpenSSH server
7. Complete installation and reboot

#### Post-Installation
```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install essential tools
sudo apt install -y build-essential git wget curl vim tmux htop

# Configure network interfaces
sudo nano /etc/netplan/00-installer-config.yaml
```

Example netplan configuration:
```yaml
network:
  version: 2
  ethernets:
    # Management interface
    ens1f0:
      dhcp4: false
      addresses: [10.0.0.100/24]
      gateway4: 10.0.0.1
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]

    # High-speed data interface
    ens1f1:
      dhcp4: false
      addresses: [192.168.100.100/24]
      mtu: 9000  # Jumbo frames
```

Apply configuration:
```bash
sudo netplan apply
```

## GPU Driver Installation

### NVIDIA Driver Installation (Ubuntu)

#### Method 1: Using Ubuntu Repository
```bash
# Add graphics-drivers PPA
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt update

# Install recommended driver
sudo ubuntu-drivers devices
sudo ubuntu-drivers autoinstall

# Or install specific version
sudo apt install nvidia-driver-545

# Reboot
sudo reboot
```

#### Method 2: Using NVIDIA Run File (Recommended for AI)
```bash
# Remove existing drivers
sudo apt purge nvidia-* -y
sudo apt autoremove -y

# Install dependencies
sudo apt install -y gcc make linux-headers-$(uname -r)

# Download NVIDIA driver
wget https://us.download.nvidia.com/XFree86/Linux-x86_64/545.29.06/NVIDIA-Linux-x86_64-545.29.06.run

# Run installer
sudo bash NVIDIA-Linux-x86_64-545.29.06.run

# Verify installation
nvidia-smi
```

### CUDA Toolkit Installation
```bash
# Download CUDA toolkit (example for CUDA 12.3)
wget https://developer.download.nvidia.com/compute/cuda/12.3.0/local_installers/cuda_12.3.0_545.23.06_linux.run

# Install CUDA
sudo sh cuda_12.3.0_545.23.06_linux.run

# Add to PATH
echo 'export PATH=/usr/local/cuda-12.3/bin:$PATH' >> ~/.bashrc
echo 'export LD_LIBRARY_PATH=/usr/local/cuda-12.3/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc
source ~/.bashrc

# Verify installation
nvcc --version
```

### cuDNN Installation
```bash
# Download cuDNN from NVIDIA website (requires account)
# Install the deb package
sudo dpkg -i cudnn-local-repo-ubuntu2204-8.9.6.50_1.0-1_amd64.deb
sudo cp /var/cudnn-local-repo-ubuntu2204-8.9.6.50/cudnn-local-08A7D361-keyring.gpg /usr/share/keyrings/
sudo apt update
sudo apt install -y libcudnn8 libcudnn8-dev
```

## AI Framework Setup

### Docker Installation (Recommended)
```bash
# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Add user to docker group
sudo usermod -aG docker $USER
newgrp docker

# Install NVIDIA Container Toolkit
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
curl -s -L https://nvidia.github.io/libnvidia-container/$distribution/libnvidia-container.list | \
    sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
    sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

sudo apt update
sudo apt install -y nvidia-container-toolkit
sudo systemctl restart docker

# Test GPU access in container
docker run --rm --gpus all nvidia/cuda:12.3.0-base-ubuntu22.04 nvidia-smi
```

### TensorFlow Installation
```bash
# Using Docker (recommended)
docker pull tensorflow/tensorflow:latest-gpu

# Run TensorFlow container
docker run --gpus all -it --rm tensorflow/tensorflow:latest-gpu python

# Or install via pip
pip install tensorflow[and-cuda]

# Verify GPU support
python -c "import tensorflow as tf; print(tf.config.list_physical_devices('GPU'))"
```

### PyTorch Installation
```bash
# Using Docker
docker pull pytorch/pytorch:latest

# Run PyTorch container
docker run --gpus all -it --rm pytorch/pytorch:latest python

# Or install via pip
pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121

# Verify GPU support
python -c "import torch; print(torch.cuda.is_available()); print(torch.cuda.device_count())"
```

## Network Configuration

### High-Performance Networking for AI

#### RDMA Configuration (InfiniBand or RoCE)
```bash
# Install RDMA packages
sudo apt install -y rdma-core ibverbs-utils perftest

# Verify RDMA devices
ibv_devices

# Test RDMA performance
# On server:
ib_write_bw

# On client:
ib_write_bw <server_ip>
```

#### Network Tuning for AI Workloads
```bash
# Create sysctl configuration
sudo nano /etc/sysctl.d/99-network-performance.conf
```

Add the following:
```
# Increase buffer sizes
net.core.rmem_max = 134217728
net.core.wmem_max = 134217728
net.ipv4.tcp_rmem = 4096 87380 67108864
net.ipv4.tcp_wmem = 4096 65536 67108864

# Enable TCP window scaling
net.ipv4.tcp_window_scaling = 1

# Increase max connections
net.core.somaxconn = 4096
net.ipv4.tcp_max_syn_backlog = 8192

# Enable TCP fast open
net.ipv4.tcp_fastopen = 3
```

Apply settings:
```bash
sudo sysctl -p /etc/sysctl.d/99-network-performance.conf
```

## Monitoring and Management

### HPE Agentless Management Service (AMS)
```bash
# Download and install AMS
wget https://downloads.linux.hpe.com/SDR/repo/ams/ubuntu/pool/non-free/amsd_2.6.4-1818.9_amd64.deb
sudo dpkg -i amsd_2.6.4-1818.9_amd64.deb

# Start AMS service
sudo systemctl enable amsd
sudo systemctl start amsd
```

### System Monitoring Tools
```bash
# Install monitoring tools
sudo apt install -y sysstat iotop nethogs nvtop

# Monitor GPU usage
watch -n 1 nvidia-smi

# Monitor system resources
htop

# Monitor GPU processes
nvtop
```

### iLO RESTful API Examples
```python
import asyncio
import aiohttp
import json

# iLO credentials - use environment variables or secrets management in production
ilo_ip = "10.0.0.100"
username = "admin"
password = "password"  # Use os.getenv('ILO_PASSWORD') in production

async def fetch_url(session, url):
    async with session.get(url) as response:
        return await response.json()

async def fetch_ilo_data():
    # Disable SSL verification for demo purposes (not recommended for production)
    # In production, either use verify=True with proper CA certificates
    # or configure iLO with a valid certificate
    connector = aiohttp.TCPConnector(ssl=False)

    # Set up headers with basic auth to avoid deprecation warnings
    auth_header = aiohttp.helpers.encode_basic_auth(username, password)
    headers = {'Authorization': auth_header}

    async with aiohttp.ClientSession(connector=connector, headers=headers) as session:
        # Define endpoints
        system_url = f"https://{ilo_ip}/redfish/v1/systems/1"
        power_url = f"https://{ilo_ip}/redfish/v1/Chassis/1/Power"

        # Fetch data concurrently
        # asyncio.gather correctly handles coroutines
        system_data, power_data = await asyncio.gather(
            fetch_url(session, system_url),
            fetch_url(session, power_url)
        )

        print("System Info:")
        print(json.dumps(system_data, indent=2))
        print("Power Metrics:")
        print(json.dumps(power_data, indent=2))

# Run the async function
asyncio.run(fetch_ilo_data())
```

## Troubleshooting

### GPU Not Detected
```bash
# Check PCI devices
lspci | grep -i nvidia

# Check GPU status
nvidia-smi

# Verify driver is loaded
lsmod | grep nvidia

# Check system logs
sudo dmesg | grep -i nvidia
sudo journalctl -u nvidia-persistenced
```

### Performance Issues
```bash
# Check CPU frequency scaling
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor

# Set to performance mode
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor

# Check GPU power limit
nvidia-smi -q -d POWER

# Increase GPU power limit (if thermal headroom available)
sudo nvidia-smi -pl 400  # Set to 400W (adjust based on your GPU)

# Check for thermal throttling
nvidia-smi dmon -s pucvmet
```

### Network Issues
```bash
# Test network connectivity
ping -c 4 <destination>

# Test network bandwidth
iperf3 -s  # On server
iperf3 -c <server_ip>  # On client

# Check network interface statistics
ip -s link show <interface>

# Monitor network traffic
sudo nethogs <interface>
```

### BIOS/Firmware Updates
```bash
# Check current firmware versions via iLO web interface
# Or using iLOrest CLI:

# Install iLOrest
wget https://downloads.linux.hpe.com/SDR/repo/ilorest/ubuntu/pool/non-free/ilorest_4.7.0-1.ubuntu22.04_amd64.deb
sudo dpkg -i ilorest_4.7.0-1.ubuntu22.04_amd64.deb

# Login to iLO
ilorest login <ilo_ip> -u <username> -p <password>

# Check firmware version
ilorest firmwareupdate

# Upload and flash firmware (download from HPE support)
ilorest flashfwpkg <firmware_file.fwpkg>
```

## Best Practices Summary

1. **Always update firmware** before deploying production workloads
2. **Use Docker containers** for consistent AI framework deployments
3. **Monitor GPU temperatures** and ensure adequate cooling
4. **Configure power redundancy** for critical workloads
5. **Use RAID** for OS and critical data protection
6. **Enable RDMA** for distributed AI training
7. **Regular backups** of configuration and models
8. **Test failover scenarios** before production deployment
9. **Document custom configurations** for disaster recovery
10. **Keep security patches** up to date

## Support Resources

- HPE Support Center: https://support.hpe.com
- NVIDIA Developer Forum: https://forums.developer.nvidia.com
- HPE Community: https://community.hpe.com
- iLO REST API Documentation: https://hewlettpackard.github.io/ilo-rest-api-docs
