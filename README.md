<!-- ======================================================= -->
<!-- HEADER BANNER: DYNAMIC GRADIENT WAVE + TWINKLE EFFECT  -->
<!-- ======================================================= -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=1,4,11,20,24&height=220&section=header&text=IT%20123%20:%20SYSTEM%20ADMINISTRATION&fontSize=34&fontColor=ffffff&animation=twinkling&fontAlignY=36&desc=Bicol%20University%20Polangui%20%7C%20BSIT-4A%20Laboratory%20Portfolio&descFontSize=16&descAlignY=58" width="100%" alt="Header Banner" />

<!-- CYBER MATRIX TERMINAL TYPING ANIMATION -->
<a href="https://github.com/KuraiKutsuki/it123-labs">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=17&duration=2000&pause=800&color=00FF66&center=true&vCenter=true&width=650&lines=%5B%2B%5D+INITIALIZING+SYSADMIN+LAB_ENVIRONMENT...;%5B%2B%5D+ORACLE+VM+VIRTUALBOX+HYPERVISOR+ONLINE;%5B%2B%5D+UBUNTU+SERVER+22.04+LTS+DEPLOYED;%5B%2B%5D+ENFORCING+RBAC+SECURITY+POLICIES+%5B770%2F750%5D;%5B%2B%5D+ALL+LABORATORY+SYSTEMS+OPERATIONAL" alt="Cyber Typing Animation" />
</a>

<br>

<p align="center">
  <img src="https://img.shields.io/badge/Course-IT%20123-007ACC?style=for-the-badge&logo=book&logoColor=white" alt="Course" />
  <img src="https://img.shields.io/badge/Class-BSIT--4A-8A2BE2?style=for-the-badge&logo=google-classroom&logoColor=white" alt="Class" />
  <img src="https://img.shields.io/badge/Environment-VirtualBox%20%7C%20Linux-E95420?style=for-the-badge&logo=virtualbox&logoColor=white" alt="Environment" />
  <img src="https://img.shields.io/badge/Status-ACTIVE-00FF66?style=for-the-badge&logo=statuspage&logoColor=black" alt="Status" />
</p>

</div>

---

## System Administration Dashboard

### Student & Course Profile

| Parameter | Configuration / Detail |
| :--- | :--- |
| **Engineers / Authors** | **Asthan Eilexer J. Patanao**<br>**Michael Justin B. Surbano** |
| **Academic Level** | Bachelor of Science in Information Technology (BSIT - 4A) |
| **Course Module** | **IT 123** – System Administration and Maintenance |
| **Department / Institution** | Computer Studies Department, **Bicol University Polangui (BU Polangui)** |
| **Repository Host** | GitHub (`KuraiKutsuki/it123-labs`) |

---

## Course Overview & Scope
This repository houses all laboratory deliverables, hypervisor setups, operating system deployments, user/group security policies, and technical reports for **IT 123: System Administration and Maintenance**. 

```text
[ Physical Workstation ]
         │
         ▼
[ Oracle VM VirtualBox Hypervisor ]
         ├──► [ Ubuntu Server 22.04 LTS VM ] ──► (OpenSSH, RBAC /labdata, /facultydata, /studentdata)
         └──► [ Windows Server VM ]         ──► (Evaluation Edition, Baseline Snapshot)
```

---

## Repository Architecture

```text
it123-labs/
│
├── README.md                     # Centralized technical dashboard & repository metadata
│
├── Week1/                        # Lab 01: Core Environment & Toolchain Provisioning
│   └── setup_test.txt            # Toolchain validation footprint
│
├── Week2/                        # Lab 02: Enterprise Virtual Machine Deployment
│   ├── lab_notes.md              # Technical specifications & baseline snapshot documentation
│   └── Lab_Week2.pdf             # Formal Lab Report 01 (Virtualization & Provisioning)
│
├── Week3/                        # Lab 03: Linux Security & Access Control (RBAC)
│   ├── lab_notes.md              # User/Group policy documentation & verification logs
│   └── Lab_Week3.pdf             # Formal Lab Report 02 (User, Group, & Permissions)
│
├── Week4/                        # Lab 04: File Systems & Storage Management
│   ├── lab_notes.md              # Storage partitioning, mounting & permission logs
│   └── IT123A_LabPerf_Patanao&Surbano.pdf # Formal Lab Report (Storage, Partitioning, & Permissions)
│
├── Week5/                        # Lab 05: System Initialization & Service Management (Preparation)
│   └── week5_notes.md            # Source-based reference; activity not yet performed
│
├── Week6/                        # Lab 06: Network Configuration & Management
│   ├── lab_notes.md              # Netplan configuration, static/DHCP & CLI diagnostic logs
│   └── Lab_Week6.pdf             # Formal Lab Report 03 (Network Configuration & Management)
│
├── Week7/                        # Lab 07: Configuring and Securing Network Services
│   ├── lab_notes.md              # DNS, DHCP, Apache, FTP & firewall configurations and results
│   └── Lab_Week7.pdf             # Lab Performance 2 (Fourth Graded Assessment)
│
└── Week10/                       # Lab 10: Firewall and VPN Configuration (Windows OS)
    ├── lab_notes.md              # Firewall rules, VPN tests, evidence limits & cleanup
    └── Lab_Week10.pdf            # Formal Lab Report (Firewall & VPN Configuration)
```

---

## Laboratory Activity Modules

### [Week 01] Toolchain & Environment Initialization
- Configured local development and version control pipeline (**Visual Studio Code** + **Git**).
- Synchronized remote repository on **GitHub** with branch tracking.
- Verified hypervisor prerequisites with **Oracle VM VirtualBox**.

### [Week 02] Virtual Machine Provisioning & Baseline Snapshots
- **Windows Server VM**: Allocated 4096 MB RAM, 2 Cores, 50 GB VDI disk, NAT adapter. Captured snapshot: `Clean Install – Windows Server`.
- **Ubuntu Server 22.04 LTS VM**: Allocated 2048 MB RAM, 2 Cores, 30 GB VDI disk, OpenSSH server suite. Captured snapshot: `Clean Install – Ubuntu Server`.
- Established clean recovery states for experimental sandboxing.

### [Week 03] Linux Identity & Role-Based Access Control (RBAC)
- Administered user lifecycles via `adduser`, `usermod`, and group provisioning with `groupadd`.
- Enforced strict POSIX file permissions (`chmod 770` vs `chmod 750`, `chown root:group`).
- Implemented institutional permission boundaries between **Faculty** and **Students**:

#### Security Access Control Matrix

| Identity | Primary Group | Target Resource | Required Access | Policy Mode | Verified Status |
| :--- | :--- | :--- | :--- | :---: | :---: |
| `faculty2` | `facultygrp` | `/facultydata` | Read & Write (`rwxrwx---`) | `770` | <img src="https://img.shields.io/badge/PERMISSION-GRANTED-00FF66?style=flat-square" alt="Granted"/> |
| `faculty2` | `facultygrp` | `/studentdata` | None (`---------`) | `750` | <img src="https://img.shields.io/badge/ACCESS-DENIED-FF0055?style=flat-square" alt="Denied"/> |
| `student4` | `studentgrp` | `/studentdata` | Read-Only (`rwxr-x---`) | `750` | <img src="https://img.shields.io/badge/READ_ONLY-VERIFIED-00C0FF?style=flat-square" alt="Read Only"/> |
| `student4` | `studentgrp` | `/facultydata` | None (`---------`) | `770` | <img src="https://img.shields.io/badge/ACCESS-DENIED-FF0055?style=flat-square" alt="Denied"/> |

### [Week 04] File Systems & Storage Management
- Partitioned virtual storage drives (`/dev/sdb` - 5 GB, `/dev/sdc` - 10 GB) using `fdisk`.
- Formatted partitions with the **ext4** filesystem (`mkfs.ext4`) and mounted them to `/mnt/data` and `/projectdata`.
- Enforced directory ownership and granular POSIX permissions (`770` vs `775`, `chown root:facultygrp`).
- Validated role-based file access controls between **Faculty** and **Students**:

#### Storage & Access Control Matrix

| Identity | Primary Group | Target Resource | Mount Point | Permission Mode | Action Tested | Verified Status |
| :--- | :--- | :--- | :--- | :---: | :--- | :---: |
| `faculty2` | `facultygrp` | `/dev/sdb1` (5 GB) | `/mnt/data` | `770` (`rwxrwx---`) | Create file (`touch`) | <img src="https://img.shields.io/badge/PERMISSION-GRANTED-00FF66?style=flat-square" alt="Granted"/> |
| `student4` | `studentgrp` | `/dev/sdb1` (5 GB) | `/mnt/data` | `770` (`rwxrwx---`) | Create file (`touch`) | <img src="https://img.shields.io/badge/ACCESS-DENIED-FF0055?style=flat-square" alt="Denied"/> |
| `faculty2` | `facultygrp` | `/dev/sdc1` (10 GB) | `/projectdata` | `775` (`rwxrwxr-x`) | Create & write file (`echo`) | <img src="https://img.shields.io/badge/PERMISSION-GRANTED-00FF66?style=flat-square" alt="Granted"/> |
| `student4` | `studentgrp` | `/dev/sdc1` (10 GB) | `/projectdata` | `775` (`rwxrwxr-x`) | Read file (`cat`) | <img src="https://img.shields.io/badge/READ_ONLY-VERIFIED-00C0FF?style=flat-square" alt="Read Only"/> |
| `student4` | `studentgrp` | `/dev/sdc1` (10 GB) | `/projectdata` | `775` (`rwxrwxr-x`) | Create & modify file (`touch`) | <img src="https://img.shields.io/badge/ACCESS-DENIED-FF0055?style=flat-square" alt="Denied"/> |

### [Week 05] System Initialization and Service Management
- Prepared a source-based Ubuntu reference for systemd targets, SSH service control, journal logs, and the Apache/vsftpd startup exercise.
- **Status:** Activity skipped; commands and expected results are reference material, with no Week 5 execution screenshots or verification results.
- **Output:** [Preparation Notes](Week5/week5_notes.md)

### [Week 06] Network Configuration and Management
- Evaluated network interface parameters, routing tables, and DNS stub resolution using `ip a`, `ip route`, and `systemd-resolved`.
- Configured static IPv4 addressing (`192.168.1.100/24`) via **Netplan** (`/etc/netplan/00-installer-config.yaml`) and evaluated subnet boundary isolation.
- Restored dynamic addressing (**DHCP**) and verified end-to-end packet transmission and Internet reachability via `ping`.
- Executed network layer diagnostics using `traceroute` hop analysis, `nslookup` domain resolution, and `ss -tuln` socket audits.
- Implemented enterprise dual-server addressing scenario (Server A static `192.168.1.150/24` vs. Server B dynamic DHCP).

#### Network Diagnostics & Verification Matrix

| Target / Operation | Command | Target Endpoint | Scope / Mode | Verified Status |
| :--- | :--- | :--- | :--- | :---: |
| Dynamic DHCP Audit | `ip a` | `enp0s3` | `192.168.254.106/24` | <img src="https://img.shields.io/badge/LEASE-ACTIVE-00FF66?style=flat-square" alt="Active"/> |
| Static IP Assignment | `sudo netplan apply` | `enp0s3` | `192.168.1.100/24` | <img src="https://img.shields.io/badge/STATIC-APPLIED-00C0FF?style=flat-square" alt="Applied"/> |
| Subnet Isolation Test | `ping -c 4` | `8.8.8.8` | Destination Unreachable | <img src="https://img.shields.io/badge/ISOLATION-CONFIRMED-FF0055?style=flat-square" alt="Confirmed"/> |
| DHCP Restoration | `sudo netplan apply` | `enp0s3` | `192.168.254.106/24` | <img src="https://img.shields.io/badge/DHCP-RESTORED-00FF66?style=flat-square" alt="Restored"/> |
| External Reachability | `ping -c 4` | `google.com` | 0% packet loss | <img src="https://img.shields.io/badge/CONNECTED-ONLINE-00FF66?style=flat-square" alt="Online"/> |
| Packet Path Tracing | `traceroute -4` | `google.com` | 7 hops recorded | <img src="https://img.shields.io/badge/ROUTE-VERIFIED-00FF66?style=flat-square" alt="Verified"/> |
| DNS Name Resolution | `nslookup` | `google.com` | Resolved `172.217.26.238` | <img src="https://img.shields.io/badge/DNS-RESOLVED-00FF66?style=flat-square" alt="Resolved"/> |
| Socket Port Audit | `ss -tuln` | Local Interfaces | Ports 22 & 53 Listening | <img src="https://img.shields.io/badge/SOCKETS-AUDITED-00FF66?style=flat-square" alt="Audited"/> |
| Server A Static IP | `sudo netplan apply` | `enp0s3` | `192.168.1.150/24` | <img src="https://img.shields.io/badge/SERVER_A-STATIC-00FF66?style=flat-square" alt="Configured"/> |

### [Week 07] Configuring and Securing Network Services
- Prepared NAT and host-only adapters with a static lab address of `192.168.1.150/24` on `enp0s8`.
- Configured **BIND9** zones for `example.local` and `company.local`; both `www` lookup tests returned `192.168.1.150`.
- Configured the **DHCP** range `192.168.1.160`–`192.168.1.170`; the restart returned without a reported error. Client leasing was not demonstrated.
- Installed **Apache**, verified its default page, and replaced it with `Welcome to Company Intranet Server IP: 192.168.1.150`, displayed in the host browser.
- Installed **vsftpd** and verified FTP connection and login. Documented `write_enable=YES` and the guide's listen-address setting; file transfers and LAN-only enforcement were not demonstrated.
- Enabled **UFW** with the guide's TCP allow rules for ports `22`, `53`, `80`, and `21`, including their IPv6 equivalents.

#### Network Services & Verification Matrix

| Service / Task | Configuration / Test | Observed Result | Verification Status |
| :--- | :--- | :--- | :--- |
| Guided DNS | `nslookup www.example.local 127.0.0.1` | Returned `192.168.1.150` | Verified |
| Company DNS | `nslookup www.company.local 127.0.0.1` | Returned `192.168.1.150` | Verified |
| DHCP | Pool `192.168.1.160`–`192.168.1.170` | Configuration and restart documented | Client leasing unverified |
| Apache | Host browser at `http://192.168.1.150` | Company welcome text and server IP displayed | Verified by IP |
| FTP | Connection and existing-account login | `230 Login successful` | Login verified; LAN-only enforcement unverified |
| UFW | `sudo ufw status` | Active; four TCP allow rules and IPv6 equivalents | Status verified |

**Week 7 Deliverables:** [Lab Notes](Week7/lab_notes.md) · [Formal Lab Report](Week7/Lab_Week7.pdf)

### [Week 10] Firewall and VPN Configuration (Windows OS)
- Used the Windows host computer and **Windows Defender Firewall with Advanced Security**; Weeks 8 and 9 had no laboratory activity.
- Created inbound TCP local-port `80` and outbound TCP remote-port `80` lab rules for the **Public** profile.
- Displayed **NeverSSL** before and after disabling the outbound Allow rule. Blocked HTTP access and incoming HTTP traffic were not demonstrated.
- Configured the **Windows built-in VPN** for a user-authorized **VPN Gate L2TP/IPsec** test server; Windows subsequently reported Connected after an initial negotiation error.
- Verified public IPv4 changing from `180.191.84.160` to `219.100.37.245`, then returning after disconnection. IPv6 tunneling was not established.
- Removed the test VPN profile and both lab firewall rules after collecting evidence; firewall-rule deletion was confirmed by the student.

#### Firewall & VPN Verification Matrix

| Task / Test | Observed Result | Verification Status |
| :--- | :--- | :--- |
| HTTP lab rules | Named inbound/outbound entries enabled for Public | Configuration documented |
| Outbound rule disabled | Enabled No; NeverSSL remained displayed | Blocking not demonstrated |
| VPN connection | Windows reports Connected | Connection status verified |
| Public IPv4 comparison | `180.191.84.160` → `219.100.37.245` → `180.191.84.160` | Before, connected, and disconnected readings documented |
| VPN-only private resource | Public test service supplied no private company resource | Access isolation not demonstrated |
| Cleanup | VPN profile removed; both lab rules deleted | Profile absence observed; rule deletion student-confirmed |

**Week 10 Deliverables:** [Lab Notes](Week10/lab_notes.md) · [Formal Lab Report](Week10/Lab_Week10.pdf)

---

## Technology Stack & Tooling

<div align="center">

| Virtualization & OS | Security & Remote Access | Version Control & CLI |
| :---: | :---: | :---: |
| <img src="https://img.shields.io/badge/Oracle_VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white" /><br><img src="https://img.shields.io/badge/Ubuntu_Server_22.04-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" /><br><img src="https://img.shields.io/badge/Windows_Server-0078D6?style=for-the-badge&logo=windows&logoColor=white" /> | <img src="https://img.shields.io/badge/OpenSSH-231F20?style=for-the-badge&logo=openssh&logoColor=white" /><br><img src="https://img.shields.io/badge/POSIX_Permissions-00599C?style=for-the-badge&logo=linux&logoColor=white" /><br><img src="https://img.shields.io/badge/RBAC_Security-008080?style=for-the-badge&logo=securityscorecard&logoColor=white" /> | <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" /><br><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" /><br><img src="https://img.shields.io/badge/GNU_Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" /> |

</div>

---

<div align="center">

<!-- ANIMATED FOOTER WAVE -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=1,4,11,20,24&height=100&section=footer" width="100%" alt="Footer Banner" />

<p align="center">
  <i>Submitted in partial fulfillment of the requirements for <b>IT 123 – System Administration and Maintenance</b></i><br>
  <b>Bicol University Polangui</b> • Department of Computer Studies
</p>

</div>
