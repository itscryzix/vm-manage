<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=220&text=STARK%20VM%20MANAGER&fontSize=58&fontColor=ffffff&fontAlignY=38&desc=Professional%20Multi-VM%20Control%20Center&descSize=20&descAlignY=58&color=0:0f172a,45:7c3aed,100:06b6d4&animation=fadeIn" width="100%" alt="Stark VM Manager banner" />

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=22&duration=2800&pause=900&color=22D3EE&center=true&vCenter=true&width=750&lines=Create+%E2%80%A2+Start+%E2%80%A2+Manage+Virtual+Machines;Powered+by+QEMU+%2B+KVM+%2B+Cloud-Init;Fast.+Simple.+Fully+Interactive." alt="Typing animation" /></a>

<br />

[![Shell Script](https://img.shields.io/badge/Shell-Bash-1f2937?style=for-the-badge&logo=gnu-bash&logoColor=22d3ee)](https://www.gnu.org/software/bash/)
[![QEMU](https://img.shields.io/badge/Virtualization-QEMU-1f2937?style=for-the-badge&logo=qemu&logoColor=a78bfa)](https://www.qemu.org/)
[![License](https://img.shields.io/badge/License-Open%20Source-1f2937?style=for-the-badge&logo=opensourceinitiative&logoColor=34d399)](#license)
[![Platform](https://img.shields.io/badge/Platform-Linux-1f2937?style=for-the-badge&logo=linux&logoColor=facc15)](https://linux.org)
[![GitHub](https://img.shields.io/badge/GitHub-itscryzix-111827?style=for-the-badge&logo=github&logoColor=white)](https://github.com/itscryzix)
[![Stars](https://img.shields.io/github/stars/itscryzix/vm-manage?style=for-the-badge&logo=github&color=7c3aed)](https://github.com/itscryzix/vm-manage/stargazers)
[![Issues](https://img.shields.io/github/issues/itscryzix/vm-manage?style=for-the-badge&logo=github&color=06b6d4)](https://github.com/itscryzix/vm-manage/issues)

</div>

---

## ⚡ Overview

**Stark VM Manager** is an interactive Bash-based control center for creating and managing Linux virtual machines with QEMU/KVM and cloud-init.

No complicated configuration files. No heavy desktop client. Just an animated terminal experience, guided setup, and complete VM control.

<div align="center">

```text
┌────────────────────────────────────────────────────┐
│  ● BOOT SYSTEM                                     │
│  ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ 100%        │
│                                                    │
│  ✔ Hypervisor Engine ................ ONLINE       │
│  ✔ CPU Virtualization ................ READY       │
│  ✔ Cloud-Init ........................ LOADED      │
│  ✔ Storage Manager ................... READY       │
│  ✔ Network Stack ..................... ONLINE      │
└────────────────────────────────────────────────────┘
```

</div>

---

## ✨ Features

| Feature | Description |
|:---|:---|
| 🧠 **Interactive Wizard** | Create a VM with guided prompts and sensible defaults |
| 🚀 **KVM Acceleration** | Automatically uses `/dev/kvm` when available |
| 🐧 **Multiple Linux Images** | Ubuntu, Debian, Fedora, CentOS Stream, AlmaLinux and Rocky Linux |
| 🌐 **Network Forwarding** | Automatic SSH forwarding plus custom host-to-guest ports |
| 🖥️ **GUI / Headless Mode** | Choose GTK graphical mode or terminal-only mode |
| 💾 **Dynamic Storage** | Create and resize QCOW2 virtual disks |
| ☁️ **Cloud-Init Ready** | Generates hostname, user, password and SSH configuration |
| 🔧 **Full VM Control** | Create, start, stop, edit, inspect, resize and delete |
| 📊 **Performance View** | Inspect QEMU process, CPU, memory and disk usage |
| 🛡️ **Image Verification** | Validates downloads with `qemu-img` and retries failed downloads |

---

## 🐧 Supported Operating Systems

| OS | Versions | Default User |
|:---|:---:|:---|
| Ubuntu | 22.04 / 24.04 | `ubuntu` |
| Debian | 11 / 12 | `debian` |
| Fedora | 40 | `fedora` |
| CentOS Stream | 9 | `centos` |
| AlmaLinux | 9 | `alma` |
| Rocky Linux | 9 | `rocky` |

---

## 📋 Requirements

- Linux host
- Bash
- QEMU system x86-64
- QEMU utilities
- `cloud-image-utils`
- `wget` or `curl`
- OpenSSL
- `ss` (usually included with `iproute2`)
- KVM is recommended, but software emulation also works

### Ubuntu / Debian

```bash
sudo apt update
sudo apt install -y \
  qemu-system-x86 qemu-utils cloud-image-utils \
  wget curl openssl iproute2
```

### Enable KVM

```bash
sudo apt install -y qemu-kvm
sudo usermod -aG kvm "$USER"
```

Log out and back in after adding your user to the `kvm` group.

---

## 🚀 Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/itscryzix/vm-manage.git
cd vm-manage
```

### 2. Make the manager executable

```bash
chmod +x vm-manage.sh
```

### 3. Launch it

```bash
./vm-manage.sh
```

The launcher will verify required tools, create the VM directory, and open the interactive control panel.

---

## 🎮 Main Menu

```text
1) Create a new VM
2) Start a VM
3) Stop a VM
4) Show VM info
5) Edit VM configuration
6) Delete a VM
7) Resize VM disk
8) Show VM performance
0) Exit
```

### Default VM Directory

```text
~/vms/
├── <vm-name>.conf
├── <vm-name>.img
└── <vm-name>-seed.iso
```

You can override the storage location:

```bash
VM_DIR="/data/virtual-machines" ./vm-manage.sh
```

---

## 🔌 SSH Access

The manager forwards SSH to `localhost` automatically.

```bash
ssh -p 2222 <username>@localhost
```

Additional port forwarding can be entered as a comma-separated list:

```text
8080:80,8443:443
```

This creates host-to-guest forwarding from ports `8080` and `8443`.

---

## 🧩 How It Works

```mermaid
flowchart LR
    A[Start Manager] --> B{KVM Available?}
    B -->|Yes| C[Enable Hardware Acceleration]
    B -->|No| D[Use Software Emulation]
    C --> E[Download Cloud Image]
    D --> E
    E --> F[Verify QCOW2 Image]
    F --> G[Generate Cloud-Init Seed]
    G --> H[Launch QEMU]
    H --> I[Forward SSH and Custom Ports]
```

---

## ⚙️ Default VM Values

| Setting | Default |
|:---|:---|
| Disk | `20G` |
| RAM | `2048 MB` |
| CPUs | `2` |
| SSH Port | `2222` |
| Display | Headless |
| VM Directory | `~/vms` |

---

## 🔐 Security Note

VM credentials are written into local configuration and cloud-init seed files. Keep the VM directory private and avoid sharing `.conf` or `.iso` files containing credentials:

```bash
chmod 700 ~/vms
```

> The script stores passwords in `.conf` files for the interactive terminal interface. Production or shared-host deployments should use stronger secret-management practices.

---

## 🧯 Troubleshooting

### KVM is unavailable

Run:

```bash
ls -l /dev/kvm
```

If the device is missing, QEMU will automatically use software emulation.

### A dependency is missing

Install the package list shown in the requirements section, then run the script again.

### SSH port is busy

Choose a free port between `23` and `65535`, or stop the process currently using that port.

### Downloaded image is invalid

The script validates the image and retries downloads automatically. Also verify internet access and DNS connectivity.

---

## 📁 Repository Structure

```text
.
├── vm-manage.sh      # Main interactive VM manager
└── README.md         # Project documentation
```

---

## 🤝 Contributing

Pull requests and suggestions are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a pull request

---

## 📜 License

Copyright © 2026 **Stark Coder (@itscryzix)**.

This project is open source. Add a `LICENSE` file to specify the exact permissions and conditions for reuse, modification, and distribution.

---

## 👨‍💻 Author

<div align="center">

### Stark Coder

**Creator & Maintainer — Stark VM Manager**

[![GitHub](https://img.shields.io/badge/GitHub-itscryzix-111827?style=flat-square&logo=github&logoColor=white)](https://github.com/itscryzix)

</div>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=90&text=Build+Fast.+Run+Smart.+Powered+by+Stark&fontSize=20&fontColor=ffffff&color=0:7c3aed,100:06b6d4&animation=twinkling" width="100%" alt="Stark footer" />

<sub>Copyright © 2026 <strong>Stark Coder</strong> • Stark VM Manager • Professional Virtualization Platform</sub>

</div>
