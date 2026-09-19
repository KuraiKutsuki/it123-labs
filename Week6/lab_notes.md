# IT 123 – Week 6 Laboratory Notes
## Network Configuration and Management (Ubuntu Server & Netplan)

> **Note:** Consistent with previous laboratory modules, network interface configuration, Netplan YAML syntax, and CLI diagnostics are executed on **Ubuntu Server 22.04 LTS** with optional Windows Server parallel comparison.

---

## 1. Overview & Objectives
The purpose of this laboratory exercise is to configure, manage, and troubleshoot IPv4 networking environments in Linux using Ubuntu Server's modern network configuration utility (**Netplan**), evaluate static versus dynamic (DHCP) addressing, and utilize standard CLI diagnostic tools.

**Key Objectives:**
- Inspect active network interfaces, routing tables, and DNS stub resolvers (`ip a`, `ip route`, `cat /etc/resolv.conf`).
- Configure static IPv4 addressing using Netplan YAML (`/etc/netplan/00-installer-config.yaml`).
- Revert and manage dynamic addressing (DHCP) via `netplan apply`.
- Conduct network layer and transport layer diagnostics using CLI utilities (`ping`, `traceroute`, `nslookup`, `ss -tuln`).
- Implement an enterprise dual-server addressing scenario: Server A configured with static IP (`192.168.1.150/24`) and Server B configured with DHCP.

---

## 2. Part 1: Baseline Network Assessment (Ubuntu Server)

Before modifying network parameters, existing interface states, assigned addresses, and kernel routing tables were audited.

### A. Active Interface Inspection
```bash
ip a
```
- **Loopback (`lo`)**: `127.0.0.1/8` (Local host interface).
- **Ethernet (`enp0s3`)**:
  - MAC Address: `08:00:27:44:9a:04`
  - Dynamic IPv4 (DHCP): `192.168.254.106/24`
  - Broadcast: `192.168.254.255`
  - Scope: `global dynamic`

### B. Routing Table & DNS Resolution
```bash
# Display default gateway and kernel routing entries
ip route
```
- **Default Route**: `default via 192.168.254.254 dev enp0s3 proto dhcp src 192.168.254.106 metric 100`
- **Local Subnet Route**: `192.168.254.0/24 dev enp0s3 proto kernel scope link src 192.168.254.106 metric 100`

```bash
# Inspect DNS stub resolver configuration
cat /etc/resolv.conf
```
- Points to `systemd-resolved` local caching stub: `nameserver 127.0.0.53`.

---

## 3. Part 2: Configuring a Static IP Address

Modern Ubuntu releases (20.04+) manage network interfaces through **Netplan**, abstracting backend renderers via structured YAML configuration files located in `/etc/netplan/`.

### A. Netplan Configuration
Opened the Netplan configuration file:
```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

**Static IP Configuration Applied:**
```yaml
# This is the network config written by 'subiquity'
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: no
      addresses:
        - 192.168.1.100/24
      gateway4: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
```

### B. Applying and Verifying Configuration
```bash
sudo netplan apply
```
*(Note: Netplan indicates `gateway4` deprecation in favor of default routes syntax, but compiles and loads successfully).*

Verification:
```bash
ip a
# Confirmed enp0s3 assigned: 192.168.1.100/24 brd 192.168.1.255
```

### C. Connectivity Testing & Subnet Isolation
```bash
ping -c 4 8.8.8.8
# Result: Destination Host Unreachable (100% packet loss)

ping -c 4 google.com
# Result: 100% packet loss (DNS / Gateway unreachable on 192.168.1.0/24 subnet)
```
- **Technical Analysis**: Because the host's physical network adapter is bridged to the `192.168.254.0/24` gateway, switching `enp0s3` to a different static subnet (`192.168.1.0/24`) without an intermediate physical router or secondary virtual interface isolates the VM from the external upstream gateway (`192.168.1.1`). This accurately illustrates subnet boundary enforcement.

---

## 4. Part 3: Switching Back to DHCP

To restore general Internet connectivity and upstream access, the interface was switched back to dynamic configuration.

### A. Netplan Configuration
```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

**Updated Configuration:**
```yaml
# This is the network config written by 'subiquity'
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: yes
```

### B. Applying Changes & Verifying Restoration
```bash
sudo netplan apply
ip a
# Confirmed enp0s3 dynamically reassigned: 192.168.254.106/24
```

Connectivity Test:
```bash
ping -c 4 google.com
```
- **Result**: `4 packets transmitted, 4 received, 0% packet loss`
- **RTT Statistics**: `rtt min/avg/max/mdev = 18.893/19.645/20.160/0.463 ms`
- Full gateway and Internet access restored.

---

## 5. Part 4: Network Troubleshooting with CLI Tools

### A. Packet Path Analysis (`traceroute`)
Installed and executed `traceroute` to trace packet traversal from the local server to Google's public edge server:
```bash
sudo apt install traceroute -y
traceroute -4 google.com
```
- **Hop 1**: `globegbroadband.net (192.168.254.254)` – Local default gateway (3.679 ms).
- **Hops 2–5**: Upstream ISP carrier routing and core transit hops (`1.37.28.209`).
- **Hop 7**: Google edge gateway (`216.239.41.252`, `172.217.26.238`).

### B. DNS Resolution Inspection (`nslookup`)
Queried domain resolution records for `google.com`:
```bash
nslookup google.com
```
- **Server**: `127.0.0.53` (Local stub resolver)
- **Resolved IPv4**: `172.217.26.238`
- **Resolved IPv6**: `2404:6800:4017:800::200e`

### C. Active Listening Sockets & Port Auditing (`ss`)
Audited open TCP and UDP listening sockets across all network interfaces:
```bash
ss -tuln
```
- `tcp LISTEN 0.0.0.0:22`: OpenSSH Server actively listening for remote administration.
- `tcp LISTEN [::]:22`: IPv6 SSH listening socket.
- `udp UNCONN 127.0.0.53%lo:53`: Local DNS stub resolver (`systemd-resolved`).
- `udp UNCONN 192.168.254.106%enp0s3:68`: Active DHCP client socket.

---

## 6. Part 5: Windows Server Comparison (Optional Reference)

In parallel Windows Server environments, equivalent network configurations are performed via GUI or PowerShell:
- **GUI Path**: `Control Panel` → `Network and Sharing Center` → `Change adapter settings` → `Properties` → `Internet Protocol Version 4 (TCP/IPv4)`:
  - IP Address: `192.168.1.101`
  - Subnet Mask: `255.255.255.0`
  - Default Gateway: `192.168.1.1`
  - DNS Server: `8.8.8.8`
- **Verification**: `ipconfig /all` and `ping google.com`.

---

## 7. Part 6: Student Exercise – Enterprise Dual-Server Scenario

### Scenario Context
An enterprise environment requires **Server A** to host persistent internal services with a predictable static IP address (`192.168.1.150/24`), while **Server B** operates on DHCP for flexible administrative use.

### A. Server A: Static IP Configuration
Configured `/etc/netplan/00-installer-config.yaml` on Server A:
```yaml
# This is the network config written by 'subiquity'
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: no
      addresses:
        - 192.168.1.150/24
      gateway4: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8]
```

Applied and validated:
```bash
sudo netplan apply
ip a
```
- **Verified Allocation**: Interface `enp0s3` configured with `192.168.1.150/24`, broadcast `192.168.1.255`.

### B. Server B: Dynamic IP Configuration (DHCP)
Configured `/etc/netplan/00-installer-config.yaml` on Server B:
```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: yes
```

Applied and validated:
```bash
sudo netplan apply
ip a
```
- **Verified Allocation**: Dynamic IP leased from DHCP server on current subnet.

---

## 8. Network Verification Matrix & Results

| Test Target / Phase | Command Used | Expected Result | Actual Result | Status |
| :--- | :--- | :--- | :--- | :---: |
| **Interface Audit** | `ip a` | List MAC & IP of `enp0s3` | Displayed `192.168.254.106/24` | ✅ Verified |
| **Routing Audit** | `ip route` | Display default gateway | Gateway `192.168.254.254` | ✅ Verified |
| **DNS Resolver** | `cat /etc/resolv.conf` | Point to systemd-resolved | Nameserver `127.0.0.53` | ✅ Verified |
| **Static IP (Lab)** | `sudo netplan apply` | Assign `192.168.1.100/24` | IP assigned to `enp0s3` | ✅ Verified |
| **Static Subnet Isolation** | `ping -c 4 8.8.8.8` | Unreachable without route | Destination Host Unreachable | ✅ Verified |
| **DHCP Restoration** | `sudo netplan apply` | Restore dynamic lease | Assigned `192.168.254.106/24` | ✅ Verified |
| **Internet Reachability** | `ping -c 4 google.com` | ICMP echo replies (0% loss) | 4 packets received, 0% loss | ✅ Verified |
| **Route Path Tracing** | `traceroute -4 google.com` | Enumerate network hops | 7 hops recorded to Google IP | ✅ Verified |
| **DNS Name Resolution** | `nslookup google.com` | Return authoritative/cache IP | `172.217.26.238` returned | ✅ Verified |
| **Socket & Port Audit** | `ss -tuln` | Display open listening ports | Ports 22 (SSH) and 53 (DNS) active | ✅ Verified |
| **Server A Static IP** | `sudo netplan apply` | Assign `192.168.1.150/24` | IP `192.168.1.150/24` active | ✅ Verified |

---

## 9. Key Concepts & Reference

| Parameter / Tool | Protocol / Layer | Function / Purpose |
| :--- | :--- | :--- |
| **Netplan** | Network Abstraction | Modern YAML-based network configuration manager for Ubuntu Linux. |
| **`ip a` / `ip route`** | Layer 3 (Network) | Modern Linux `iproute2` utilities replacing legacy `ifconfig` and `route`. |
| **`gateway4` / `routes`** | Routing | Defines the default next-hop router for egress packets destined outside the subnet. |
| **`systemd-resolved`** | Layer 7 (Application / DNS) | Local DNS cache and stub resolver running on `127.0.0.53`. |
| **`traceroute`** | Layer 3 (ICMP / UDP TTL) | Diagnoses latency and identifies intermediate gateway hops via TTL expiration. |
| **`ss -tuln`** | Layer 4 (Transport) | Dumps active TCP/UDP listening sockets without name resolution overhead. |

---

## 10. Deliverables
- **Lab Notes**: [lab_notes.md](file:///d:/it123-labs/Week6/lab_notes.md)
- **Formal Lab Report**: [Lab_Week6.pdf](file:///d:/it123-labs/Week6/Lab_Week6.pdf) (Third Graded Assessment)
