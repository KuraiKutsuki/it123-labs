# IT 123 – Week 2 Laboratory Notes
## Installing and Configuring Windows & Linux Virtual Machines in VirtualBox

---

## 1. Overview & Objectives
The purpose of this laboratory exercise is to set up a virtualized server environment using Oracle VM VirtualBox for future system administration and networking labs.

**Key Objectives Completed:**
- Installed and configured **Windows Server (64-bit)**.
- Installed and configured **Ubuntu Server 22.04 LTS (64-bit)** with OpenSSH.
- Allocated CPU, RAM, storage, and network adapters according to lab specifications.
- Created initial baseline recovery snapshots for both virtual machines.

---

## 2. Virtual Machine Specifications Summary

| Specification | Windows Server VM | Ubuntu Server VM |
| :--- | :--- | :--- |
| **VM Name** | `Windows_Server` | `Ubuntu_Server` |
| **OS Type / Version** | Microsoft Windows (Windows Server 2019/2022 64-bit) | Linux (Ubuntu 64-bit / 22.04 LTS) |
| **RAM (Memory)** | 4096 MB (4 GB) | 2048 MB (2 GB) |
| **Processor (CPU)** | 2 Cores | 2 Cores |
| **Virtual Disk (VDI)** | 50 GB (Dynamically Allocated) | 30 GB (Dynamically Allocated) |
| **Network Adapter** | NAT / Bridged Adapter | NAT / Bridged Adapter |
| **Additional Packages** | Default Server Utilities & Server Manager | OpenSSH Server |
| **Snapshot Name** | `Clean Install – Windows Server` | `Clean Install – Ubuntu Server` |

---

## 3. Installation & Configuration Steps

### Part 1: Windows Server Setup
1. **VM Creation**: Created a new VirtualBox VM named `Windows_Server` with Windows 64-bit profile.
2. **Resource Allocation**: Configured 4096 MB RAM and 2 CPU cores. Created a 50 GB dynamically allocated VDI hard disk.
3. **Storage & Boot**: Mounted the Windows Server Evaluation ISO into the optical drive.
4. **OS Installation**:
   - Completed standard Windows Server installation wizard.
   - Configured administrator credentials.
5. **Post-Install & Snapshot**:
   - Verified network adapter connectivity.
   - Captured initial snapshot: `Clean Install – Windows Server`.

---

### Part 2: Ubuntu Server Setup
1. **VM Creation**: Created a new VirtualBox VM named `Ubuntu_Server` with Ubuntu 64-bit profile.
2. **Resource Allocation**: Configured 2048 MB RAM and 2 CPU cores. Created a 30 GB dynamically allocated VDI hard disk.
3. **Storage & Boot**: Mounted the Ubuntu Server 22.04 LTS live ISO.
4. **OS Installation**:
   - Configured language and network defaults.
   - Enabled **OpenSSH Server** installation for remote administration in upcoming labs.
   - Created the administrative user account.
5. **Post-Install & Snapshot**:
   - Verified successful terminal login and package status.
   - Captured initial snapshot: `Clean Install – Ubuntu Server`.

---

## 4. Verification and Deliverables
- **System Login**: Both servers boot cleanly to their respective operating systems (Windows Desktop/Server Manager and Ubuntu command-line prompt).
- **Snapshots**: Baseline clean snapshots created to allow quick rollbacks during future laboratory experiments.
- **Detailed Report**: Full step-by-step documentation and screenshots are available in the Week 2 Lab Report PDF.
