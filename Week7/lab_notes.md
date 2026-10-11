# IT 123 - Week 7 Laboratory Notes
## Configuring and Securing Network Services (Ubuntu Server)

> **Scope:** Ubuntu Server only, following the professor's instruction reported for this laboratory. These notes record the configurations and results documented on 2026-10-11; they are not a new live inspection of the VM. Passwords are excluded.

---

## 1. Overview & Objectives

The purpose of this laboratory is to configure DNS, DHCP, HTTP, and FTP services, apply the firewall settings in the Week 7 guide, and create an internal company page.

**Key Objectives:**
- Configure BIND9 zones for the guided `example.local` example and the `company.local` student exercise.
- Configure a DHCP address pool of `192.168.1.160` through `192.168.1.170`.
- Install Apache and display the required intranet welcome text.
- Configure vsftpd and test FTP connection and authentication.
- Apply the guide's UFW rules and record their actual status.

The deliverable requires DNS and Apache demonstrations. DHCP and FTP demonstrations are optional if time allows; both were attempted here.

**Sources:** The original Week 7 laboratory guide, the screenshots in [Lab_Week7.pdf](Lab_Week7.pdf), and the results observed during the laboratory session. Commands derived for the student exercise are identified below. Line breaks and indentation restore the guide's flattened examples without changing their values.

---

## 2. Supporting Network Preparation

The initial bridged connection used `192.168.254.105/24`, while the guide required the server address `192.168.1.150`. A separate host-only lab network was created with user authorization to retain the guide's address while keeping a NAT adapter for package downloads.

This was supporting setup outside the original weekly guide. It was not presented as a professor-approved alternative or an additional assignment requirement.

### A. VirtualBox Configuration

| Component | Documented Configuration |
| :--- | :--- |
| VM | `Ubuntu_Server` |
| Adapter 1 | NAT; cable connected |
| Adapter 2 | Host-only; `VirtualBox Host-Only Ethernet Adapter #3`; cable connected |
| Dedicated host-only adapter | Host address `192.168.1.1`; mask `255.255.255.0` |
| VirtualBox DHCP on the dedicated adapter | Disabled |
| Guest NAT interface | `enp0s3`, dynamic address `10.0.2.15/24` |
| Guest lab interface | `enp0s8`, static address `192.168.1.150/24` |

### B. Netplan Configuration

File: `/etc/netplan/00-installer-config.yaml`

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: yes
    enp0s8:
      dhcp4: no
      addresses:
        - 192.168.1.150/24
```

Applied and inspected using the reused Week 6 commands:

```bash
sudo netplan apply
ip a
```

**Observed Result:** `enp0s3` retained `10.0.2.15/24`, and `enp0s8` displayed `192.168.1.150/24` with a permanent lifetime. Later package downloads completed through the configured environment.

**Network Limit:** The host-only host address `192.168.1.1` is not thereby an Internet gateway. No routing or Internet-sharing configuration for DHCP clients was demonstrated.

**PDF Evidence:** Pages 2-5.

---

## 3. Part 1: DNS Configuration - Guided Example

### A. BIND9 Installation

The guide's installation sequence is:

```bash
sudo apt update
sudo apt install bind9 bind9utils -y
```

The installation screenshot records BIND9 and related utilities being set up and the terminal returning to the prompt.

### B. Zone Declaration

```bash
sudo nano /etc/bind/named.conf.local
```

```text
zone "example.local" {
    type master;
    file "/etc/bind/db.example.local";
};
```

### C. Zone Database

```bash
sudo cp /etc/bind/db.local /etc/bind/db.example.local
sudo nano /etc/bind/db.example.local
```

The documented records were:

```text
@ IN SOA ns1.example.local. admin.example.local. (
    1       ; Serial
    604800  ; Refresh
    86400   ; Retry
    2419200 ; Expire
    604800  ; Negative Cache TTL
)

@   IN NS ns1.example.local.
ns1 IN A  192.168.1.150
www IN A  192.168.1.150
```

### D. Restart & Lookup

```bash
sudo systemctl restart bind9
nslookup www.example.local 127.0.0.1
```

**Observed Result:** The local DNS server at `127.0.0.1#53` returned `www.example.local` with address `192.168.1.150`.

**PDF Evidence:** Installation on page 2; declaration/database on page 5; successful lookup on page 6.

---

## 4. Part 2: DHCP Configuration

### A. Installation & Subnet Configuration

```bash
sudo apt install isc-dhcp-server -y
sudo nano /etc/dhcp/dhcpd.conf
```

```text
subnet 192.168.1.0 netmask 255.255.255.0 {
    range 192.168.1.160 192.168.1.170;
    option routers 192.168.1.1;
    option domain-name-servers 8.8.8.8, 8.8.4.4;
}
```

The router and DNS options were retained from the guide. The router option does not establish that the host-only host forwards traffic.

### B. Service Restart

```bash
sudo systemctl restart isc-dhcp-server
```

**Observed Result:** Installation completed, the subnet block was documented, and the restart returned to the prompt without a reported error.

**Verification Limit:** No DHCP client lease or automatic client addressing was demonstrated. A successful restart alone does not verify lease delivery.

**PDF Evidence:** Installation on page 6; subnet configuration and restart on page 7.

---

## 5. Part 3: HTTP Service - Apache

```bash
sudo apt install apache2 -y
```

Opened the following address in the host browser:

```text
http://192.168.1.150
```

**Observed Result:** The Apache2 Default Page displayed its "It works!" heading. This verified host-browser HTTP access by IP before replacing the default page.

**PDF Evidence:** Installation on page 7; browser result on page 8.

---

## 6. Part 4: FTP Service

### A. Installation & Configuration

```bash
sudo apt install vsftpd -y
sudo nano /etc/vsftpd.conf
```

The guide's setting was enabled by removing the leading comment marker:

```text
write_enable=YES
```

Existing settings visible in the screenshots included `anonymous_enable=NO`, `local_enable=YES`, `listen=NO`, and `listen_ipv6=YES`.

### B. Restart, Connection & Authentication

```bash
sudo systemctl restart vsftpd
ftp 192.168.1.150
```

**Observed Results:**
- The server accepted the connection and returned `220 (vsFTPd 3.0.5)`.
- An initial wrong password produced `530 Login incorrect`.
- Retrying authentication with the existing `administrator` account returned `230 Login successful` and an `ftp>` prompt. No password is included here.

The interactive retry `user administrator` was requested during the session; it is not printed in the weekly guide.

**Verification Limit:** Connection and login were verified. File upload, download, and write operations were not tested.

**PDF Evidence:** Installation on page 8; configuration/connection on page 9; successful login on page 10.

---

## 7. Part 5: Securing Services

### A. FTP Listen-Address Setting

Added the guide's line to `/etc/vsftpd.conf`:

```text
listen_address=192.168.1.150
```

**Observed Result:** The setting is visible in the configuration screenshot.

**Verification Limit:** The screenshot does not prove LAN-only enforcement or that the running service adopted this edit. Existing `listen=NO` and `listen_ipv6=YES` remained visible, and no post-edit restart or restriction test was recorded. These notes therefore do not claim that FTP access was successfully restricted to LAN users.

### B. UFW Firewall

The guide's commands were executed separately and in order:

```bash
sudo ufw allow 22/tcp
sudo ufw allow 53/tcp
sudo ufw allow 80/tcp
sudo ufw allow 21/tcp
sudo ufw enable
sudo ufw status
```

**Observed Result:** UFW reported active and enabled on system startup. The status output showed `ALLOW Anywhere` for TCP ports 22, 53, 80, and 21, plus their IPv6 equivalents.

These are the rules printed in the guide. They do not themselves demonstrate LAN-only source restrictions or successful operation of every service.

**PDF Evidence:** FTP setting on page 10; UFW commands/status on page 11.

---

## 8. Part 6: Student Exercise - Company Intranet

### A. Company DNS Zone

Kept the guided `example.local` zone and added a separate exercise zone to `/etc/bind/named.conf.local`:

```text
zone "company.local" {
    type master;
    file "/etc/bind/db.company.local";
};
```

**Task-derived, not printed verbatim:** The following commands and company records reuse Part 1's method for the explicit `company.local` exercise.

```bash
sudo nano /etc/bind/named.conf.local
sudo cp /etc/bind/db.local /etc/bind/db.company.local
sudo nano /etc/bind/db.company.local
```

```text
@ IN SOA ns1.company.local. admin.company.local. (
    1       ; Serial
    604800  ; Refresh
    86400   ; Retry
    2419200 ; Expire
    604800  ; Negative Cache TTL
)

@   IN NS ns1.company.local.
ns1 IN A  192.168.1.150
www IN A  192.168.1.150
```

Restarted using Part 1's command and adapted its lookup to the exercise name:

```bash
sudo systemctl restart bind9
nslookup www.company.local 127.0.0.1
```

**Observed Result:** The first query had four `w` characters (`wwww.company.local`) and returned `NXDOMAIN`. The corrected three-`w` query returned `www.company.local` with address `192.168.1.150` from `127.0.0.1#53`.

### B. DHCP Exercise Range

The Part 2 configuration already contained the required `192.168.1.160` through `192.168.1.170` pool. It was retained without repeating the installation. Client lease delivery remains unverified.

### C. Company Web Page

The exercise specified replacing `index.html`; the previously displayed Apache default page identified its location as `/var/www/html/index.html`.

**Task-derived, not printed verbatim:** Reused the guide's Nano editing method for that file:

```bash
sudo nano /var/www/html/index.html
```

Replaced the old contents with the required text and the server IP:

```text
Welcome to Company Intranet Server IP: 192.168.1.150
```

Opened/refreshed the Part 3 host-browser address:

```text
http://192.168.1.150
```

**Observed Result:** The browser displayed the complete company welcome text and `192.168.1.150`.

The DNS query and the browser test are separate evidence: the browser used the IP address. Browser access through `www.company.local` was not demonstrated.

### D. FTP Exercise Status

FTP connection and authentication succeeded in Part 4. The Part 5 listen-address setting was documented, but LAN-only enforcement remains unverified.

**PDF Evidence:** Company zone declaration/database on page 11; successful corrected lookup, replacement page, and browser result on page 12.

---

## 9. Verification Matrix & Results

| Task / Test | Documented Result | Evidence Status | PDF Page(s) |
| :--- | :--- | :--- | :--- |
| Static lab address | `enp0s8` displays `192.168.1.150/24` | Observed | 4-5 |
| Guided DNS lookup | `www.example.local` returns `192.168.1.150` | Verified by lookup | 6 |
| DHCP address pool | Range `192.168.1.160`-`192.168.1.170` | Configuration observed | 7 |
| DHCP restart | Returned without a reported error | Restart response observed | 7 |
| DHCP client lease | No client lease test recorded | Unverified | Not demonstrated |
| Default Apache page | Default page displayed from host | Verified by browser | 8 |
| FTP write-enable | Active `write_enable=YES` | Configuration observed; write operation untested | 9 |
| FTP connection/login | Greeting received; `230 Login successful` | Verified by server response | 9-10 |
| FTP listen address | `listen_address=192.168.1.150` | Configuration observed | 10 |
| FTP LAN-only enforcement | No restriction test recorded | Unverified | Not demonstrated |
| UFW | Active; four TCP allow rules and IPv6 equivalents | Observed status | 11 |
| Company DNS lookup | `www.company.local` returns `192.168.1.150` | Verified by corrected lookup | 12 |
| Custom intranet page | Required welcome text and IP displayed | Verified by IP-based browser test | 12 |

The required DNS and Apache demonstrations have successful evidence. Optional DHCP/FTP results are reported only to the extent demonstrated.

---

## 10. Deliverables

- **Lab Notes:** [lab_notes.md](lab_notes.md)
- **Formal Lab Report:** [Lab_Week7.pdf](Lab_Week7.pdf) - 12 pages; Lab Performance 2, Fourth Graded Assessment.
- **PDF Status:** Saved by the student and reviewed on 2026-10-11.
- **GitHub Push / LMS Submission:** Not verified during this review.

**Presentation Review:** The PDF contains the required company DNS and Apache results, with screenshots and captions in the guide's part order. The cover correction to `1st Sem.` was verified on 2026-10-11. Existing screenshot sizes were retained at the student's request. The PDF was preserved unchanged during the subsequent publication preparation.
