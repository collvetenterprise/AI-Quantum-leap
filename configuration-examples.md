# HPE ProLiant Gen2 Configuration Examples

This directory contains sample configuration files for various AI and quantum computing workloads on HPE ProLiant Gen2 servers.

## AI Training Configuration

### Large Language Model Training
**Use Case**: Training large transformer models (BERT, GPT, etc.)

**Hardware Configuration**:
- Model: HPE ProLiant DL380 Gen2
- CPUs: 2x Intel Xeon 8480+ (56 cores, 2.0 GHz)
- Memory: 2048 GB DDR5-4800
- GPUs: 8x NVIDIA A100 80GB (NVLink)
- Storage: 4x 7.68TB NVMe SSD (RAID 10)
- Network: 2x 200Gb InfiniBand HDR

**Software Stack**:
```yaml
os: Ubuntu 22.04 LTS
cuda: 12.3
cudnn: 8.9
nccl: 2.19
driver: nvidia-545
frameworks:
  - pytorch: 2.1.0
  - transformers: 4.35.0
  - deepspeed: 0.12.0
  - flash-attention: 2.3.0
```

**BIOS Settings**:
```
Power Profile: Maximum Performance
Turbo Boost: Enabled
Hyperthreading: Enabled
NUMA: Enabled
C-States: Disabled
PCIe Gen5: Enabled
SR-IOV: Enabled
```

**Network Configuration**:
```bash
# Enable RDMA
echo 'options mlx5_core roce_enable=1' | sudo tee /etc/modprobe.d/mlx5.conf

# Set MTU
ip link set dev ib0 mtu 4092

# Enable IP over InfiniBand
echo 'connected' | sudo tee /sys/class/net/ib0/mode
```

---

## Computer Vision Training

### Image Classification and Object Detection
**Use Case**: Training ResNet, EfficientNet, YOLO models

**Hardware Configuration**:
- Model: HPE ProLiant DL380 Gen2
- CPUs: 2x Intel Xeon 8460+ (32 cores, 2.3 GHz)
- Memory: 1024 GB DDR5-4800
- GPUs: 4x NVIDIA A100 40GB
- Storage: 8x 3.84TB NVMe SSD (RAID 6)
- Network: 2x 100GbE

**Software Stack**:
```yaml
os: Ubuntu 22.04 LTS
cuda: 12.2
cudnn: 8.9
driver: nvidia-545
frameworks:
  - tensorflow: 2.15.0
  - keras: 3.0.0
  - opencv: 4.8.0
  - albumentations: 1.3.0
storage:
  - dali: 1.30.0  # NVIDIA Data Loading Library
```

**Docker Compose Configuration**:
```yaml
version: '3.8'

services:
  training:
    image: nvcr.io/nvidia/tensorflow:23.11-tf2-py3
    runtime: nvidia
    environment:
      - NVIDIA_VISIBLE_DEVICES=all
      - TF_FORCE_GPU_ALLOW_GROWTH=true
    volumes:
      - /data/datasets:/datasets
      - /data/models:/models
      - /data/logs:/logs
    shm_size: 128gb
    ipc: host
    network_mode: host
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
```

---

## AI Inference Configuration

### Real-Time Inference Server
**Use Case**: Low-latency inference for production workloads

**Hardware Configuration**:
- Model: HPE ProLiant DL360 Gen2
- CPUs: 2x Intel Xeon 8360Y (36 cores, 2.4 GHz)
- Memory: 512 GB DDR5-4800
- GPUs: 4x NVIDIA L40S
- Storage: 2x 1.92TB NVMe SSD (RAID 1)
- Network: 2x 25GbE

**Software Stack**:
```yaml
os: Ubuntu 22.04 LTS
cuda: 12.2
cudnn: 8.9
tensorrt: 8.6.1
driver: nvidia-545
inference:
  - triton-server: 23.11
  - onnx-runtime: 1.16.0
```

**Triton Inference Server Configuration**:
```json
{
  "model_repository": "/models",
  "backend_config": {
    "tensorrt": {
      "backend": "tensorrt",
      "optimization_level": 3,
      "enable_fp16": true
    }
  },
  "instance_group": [
    {
      "count": 4,
      "kind": "KIND_GPU",
      "gpus": [0, 1, 2, 3]
    }
  ],
  "dynamic_batching": {
    "preferred_batch_size": [8, 16, 32],
    "max_queue_delay_microseconds": 100
  }
}
```

**NGINX Load Balancer Configuration**:
```nginx
upstream triton_servers {
    least_conn;
    server 192.168.1.101:8000 max_fails=3 fail_timeout=30s;
    server 192.168.1.102:8000 max_fails=3 fail_timeout=30s;
    server 192.168.1.103:8000 max_fails=3 fail_timeout=30s;
    server 192.168.1.104:8000 max_fails=3 fail_timeout=30s;
}

server {
    listen 80;

    location / {
        proxy_pass http://triton_servers;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_connect_timeout 30s;
        proxy_send_timeout 30s;
        proxy_read_timeout 30s;
    }
}
```

---

## Quantum Computing Simulation

### Quantum Circuit Simulation
**Use Case**: Classical simulation of quantum circuits for algorithm development

**Hardware Configuration**:
- Model: HPE ProLiant DL385 Gen2
- CPUs: 2x AMD EPYC 9554 (64 cores, 3.1 GHz)
- Memory: 4096 GB DDR5-4800 (large memory for state vectors)
- GPUs: 2x NVIDIA A100 80GB
- Storage: 4x 7.68TB NVMe SSD (RAID 5)
- Network: 2x 100GbE with RDMA

**Software Stack**:
```yaml
os: Ubuntu 22.04 LTS
cuda: 12.3
driver: nvidia-545
quantum_frameworks:
  - qiskit: 0.45.0
  - qiskit-aer-gpu: 0.13.0
  - cirq: 1.3.0
  - pennylane: 0.33.0
  - cuquantum: 23.10
python: 3.11
```

**Qiskit Configuration**:
```python
# qiskit_config.py
from qiskit import QuantumCircuit, transpile
from qiskit_aer import AerSimulator
from qiskit_aer.noise import NoiseModel

# GPU-accelerated simulator
simulator = AerSimulator(
    method='statevector',
    device='GPU',
    precision='double',
    max_parallel_threads=128,
    max_parallel_experiments=2,
    max_memory_mb=327680  # 320 GB per GPU
)

# Quantum circuit example
def create_quantum_circuit(num_qubits):
    qc = QuantumCircuit(num_qubits)
    # Add quantum gates
    for i in range(num_qubits):
        qc.h(i)
    for i in range(num_qubits - 1):
        qc.cx(i, i+1)
    qc.measure_all()
    return qc

# Run simulation
qc = create_quantum_circuit(30)  # 30 qubits
compiled_circuit = transpile(qc, simulator)
job = simulator.run(compiled_circuit, shots=10000)
result = job.result()
counts = result.get_counts()
```

**cuQuantum Configuration**:
```python
# cuquantum_config.py
import cupy as cp
from cuquantum import CircuitToEinsum, contract

# Configure GPU memory
cp.cuda.set_allocator(cp.cuda.MemoryPool().malloc)

# High-performance tensor network simulation
class QuantumSimulator:
    def __init__(self, num_gpus=2):
        self.num_gpus = num_gpus
        self.devices = [cp.cuda.Device(i) for i in range(num_gpus)]

    def simulate_circuit(self, circuit, shots=1000):
        # Convert circuit to tensor network
        converter = CircuitToEinsum(circuit)
        expr, operands = converter.state_vector()

        # Multi-GPU contraction
        with self.devices[0]:
            result = contract(
                expr,
                *operands,
                optimize={'method': 'auto-hq'},
                options={'device_id': list(range(self.num_gpus))}
            )

        return result
```

---

## Distributed Training Configuration

### Multi-Node AI Training Cluster
**Use Case**: Training models across multiple servers

**Cluster Configuration**:
- Nodes: 4x HPE ProLiant DL380 Gen2
- Per Node:
  - CPUs: 2x Intel Xeon 8480+
  - Memory: 2048 GB DDR5
  - GPUs: 8x NVIDIA H100 80GB
  - Storage: 4x 7.68TB NVMe SSD
  - Network: 2x 400Gb InfiniBand NDR

**Software Stack**:
```yaml
os: Ubuntu 22.04 LTS
cuda: 12.3
driver: nvidia-545
mpi: openmpi-4.1.5
nccl: 2.19
frameworks:
  - pytorch: 2.1.0
  - horovod: 0.28.1
  - deepspeed: 0.12.0
  - megatron-lm: 4.0.0
orchestration:
  - kubernetes: 1.28
  - kubeflow: 1.8
```

**Kubernetes GPU Node Configuration**:
```yaml
apiVersion: v1
kind: Node
metadata:
  name: hpe-proliant-node-1
  labels:
    node-role.kubernetes.io/gpu: "true"
    gpu-type: h100
    nvidia.com/gpu.count: "8"
spec:
  capacity:
    cpu: "224"
    memory: 2097152Mi
    nvidia.com/gpu: "8"
  allocatable:
    cpu: "220"
    memory: 2048000Mi
    nvidia.com/gpu: "8"
```

**Distributed Training Job**:
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: distributed-training-llm
spec:
  parallelism: 32  # 4 nodes x 8 GPUs
  completions: 1
  template:
    spec:
      containers:
      - name: training
        image: nvcr.io/nvidia/pytorch:23.11-py3
        command:
          - torchrun
          - --nproc_per_node=8
          - --nnodes=4
          - --node_rank=${NODE_RANK}
          - --master_addr=hpe-proliant-node-1
          - --master_port=29500
          - train.py
        resources:
          requests:
            nvidia.com/gpu: 8
            cpu: 56
            memory: 512Gi
          limits:
            nvidia.com/gpu: 8
            cpu: 56
            memory: 512Gi
        env:
        - name: NCCL_DEBUG
          value: "INFO"
        - name: NCCL_IB_DISABLE
          value: "0"
        - name: NCCL_NET_GDR_LEVEL
          value: "5"
        volumeMounts:
        - name: datasets
          mountPath: /datasets
        - name: models
          mountPath: /models
      volumes:
      - name: datasets
        persistentVolumeClaim:
          claimName: training-datasets
      - name: models
        persistentVolumeClaim:
          claimName: trained-models
      restartPolicy: OnFailure
```

**DeepSpeed Configuration**:
```json
{
  "train_batch_size": 256,
  "gradient_accumulation_steps": 1,
  "optimizer": {
    "type": "Adam",
    "params": {
      "lr": 3e-5,
      "betas": [0.9, 0.999],
      "eps": 1e-8,
      "weight_decay": 0.01
    }
  },
  "fp16": {
    "enabled": false
  },
  "bf16": {
    "enabled": true
  },
  "zero_optimization": {
    "stage": 3,
    "offload_optimizer": {
      "device": "cpu",
      "pin_memory": true
    },
    "offload_param": {
      "device": "cpu",
      "pin_memory": true
    },
    "overlap_comm": true,
    "contiguous_gradients": true,
    "reduce_bucket_size": 5e8,
    "stage3_prefetch_bucket_size": 5e8,
    "stage3_param_persistence_threshold": 1e6
  },
  "gradient_clipping": 1.0,
  "steps_per_print": 100,
  "wall_clock_breakdown": false
}
```

---

## Power Management Configuration

### Optimal Power Settings for AI Workloads

**iLO Power Capping Configuration**:
```python
# power_management.py
import redfish
import os

# Connect to iLO
# Use environment variables for credentials in production
ilo_host = "https://10.0.0.100"
ilo_user = os.getenv('ILO_USER', 'admin')
ilo_pass = os.getenv('ILO_PASSWORD', '<your_password>')  # Replace or set ILO_PASSWORD env var

client = redfish.redfish_client(base_url=ilo_host, username=ilo_user, password=ilo_pass)
client.login(auth="session")

# Get power capabilities
response = client.get("/redfish/v1/Chassis/1/Power")
power_data = response.dict

# Set power cap (in watts)
power_cap = 2400  # watts

body = {
    "PowerControl": [{
        "PowerLimit": {
            "LimitInWatts": power_cap,
            "LimitException": "LogEventOnly"
        }
    }]
}

response = client.patch("/redfish/v1/Chassis/1/Power", body=body)
print(f"Power cap set to {power_cap}W: {response.status}")

client.logout()
```

**Dynamic Power Scaling Script**:
```bash
#!/bin/bash
# dynamic_power.sh

# Monitor GPU utilization and adjust power limits
while true; do
    # Get average GPU utilization
    gpu_util=$(nvidia-smi --query-gpu=utilization.gpu --format=csv,noheader,nounits | awk '{sum+=$1} END {print sum/NR}')

    if (( $(echo "$gpu_util > 90" | bc -l) )); then
        # High utilization: max power
        nvidia-smi -pl 450
        echo "GPU utilization: ${gpu_util}% - Setting max power (450W)"
    elif (( $(echo "$gpu_util < 30" | bc -l) )); then
        # Low utilization: reduced power
        nvidia-smi -pl 300
        echo "GPU utilization: ${gpu_util}% - Setting reduced power (300W)"
    else
        # Medium utilization: balanced power
        nvidia-smi -pl 375
        echo "GPU utilization: ${gpu_util}% - Setting balanced power (375W)"
    fi

    sleep 60
done
```

---

## Monitoring and Alerting Configuration

### Prometheus + Grafana Setup

**NVIDIA DCGM Exporter**:
```yaml
# docker-compose.yml
version: '3.8'

services:
  dcgm-exporter:
    image: nvcr.io/nvidia/k8s/dcgm-exporter:3.2.5-3.2.0-ubuntu22.04
    runtime: nvidia
    environment:
      - NVIDIA_VISIBLE_DEVICES=all
      - DCGM_EXPORTER_LISTEN=:9400
    ports:
      - "9400:9400"
    cap_add:
      - SYS_ADMIN
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]

  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_PASSWORD:-admin_default}
      - GF_INSTALL_PLUGINS=grafana-piechart-panel

volumes:
  prometheus-data:
  grafana-data:
```

**Prometheus Configuration**:
```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'dcgm'
    static_configs:
      - targets: ['dcgm-exporter:9400']

  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter:9100']

  - job_name: 'ilo'
    static_configs:
      - targets: ['10.0.0.100:443']
    metrics_path: '/redfish/v1/Chassis/1/Power'
    scheme: https
    tls_config:
      insecure_skip_verify: true
```

---

## Security Configuration

### Secure Boot and TPM Configuration

**Enable Secure Boot via iLO**:
```bash
# Using iLOrest CLI
ilorest login <ilo_ip> -u ${ILO_USER:-admin} -p $ILO_PASSWORD
ilorest set SecureBootEnable=True --selector=SecureBoot
ilorest reboot
```

**TPM 2.0 Configuration**:
```bash
# Install TPM tools
sudo apt install -y tpm2-tools

# Initialize TPM
sudo tpm2_startup -c

# Create primary key
tpm2_createprimary -C o -g sha256 -G rsa -c primary.ctx

# Generate and seal encryption key
dd if=/dev/urandom bs=32 count=1 of=data.key
tpm2_create -C primary.ctx -i data.key -u key.pub -r key.priv
```

**LUKS Encryption with TPM**:
```bash
# Encrypt data partition
sudo cryptsetup luksFormat /dev/nvme0n1p3

# Add TPM key slot
sudo systemd-cryptenroll /dev/nvme0n1p3 --tpm2-device=auto

# Update crypttab
echo "data UUID=$(blkid -s UUID -o value /dev/nvme0n1p3) none tpm2-device=auto" | sudo tee -a /etc/crypttab
```

## Summary

These configuration examples provide starting points for various AI and quantum computing workloads on HPE ProLiant Gen2 servers. Adjust parameters based on your specific requirements, workload characteristics, and available hardware resources.

For more detailed information, refer to:
- `hpe-proliant-gen2-specs.md` - Hardware specifications
- `deployment-guide.md` - Deployment procedures
- HPE Support documentation
- NVIDIA GPU optimization guides
