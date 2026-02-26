# NVIDIA GeForce RTX 5080 on Rocky Linux 10

How to install the NVIDIA GeForce RTX 5080 (GB203 — Blackwell) drivers on Rocky Linux 10.1.

## Requirements

- Rocky Linux 10.1 (Red Quartz)
- Kernel headers and build tools (install if missing):

```bash
sudo dnf install kernel-devel kernel-headers gcc make dkms
```

## Why open kernel modules?

NVIDIA **requires** the open kernel module for Blackwell GPUs (RTX 5xxx / GB2xx series). The proprietary kernel module will not initialize the card. Driver **570+** is needed; this guide uses **590.48.01**.

## Installation

### 1. Add the NVIDIA CUDA repository

```bash
sudo dnf config-manager --add-repo https://developer.download.nvidia.com/compute/cuda/repos/rhel10/x86_64/cuda-rhel10.repo
```

### 2. Import the GPG key

```bash
sudo rpm --import https://developer.download.nvidia.com/compute/cuda/repos/rhel10/x86_64/CDF6BA43.pub
```

### 3. Install the driver

```bash
sudo dnf install nvidia-open nvidia-driver nvidia-driver-libs
```

- `nvidia-open` — open kernel module (mandatory for Blackwell)
- `nvidia-driver` — userspace driver
- `nvidia-driver-libs` — driver libraries

DKMS will automatically build the kernel module for your running kernel.

### 4. Reboot

```bash
sudo reboot
```

### 5. Verify

```bash
nvidia-smi
```

You should see the RTX 5080 listed with driver version 590.48.01.

## Notes

- The `nvidia-driver:open-dkms` DNF module does **not** work on EL10 (modularity is deprecated in DNF5). Use the direct package install above.
- EPEL must be enabled: `sudo dnf install epel-release`
- The CUDA repo replaces the need for RPM Fusion for driver installation.
