# IT 123 – Week 4 Laboratory Notes
## File Systems and Storage Management (Ubuntu Server)

> **Note:** Consistent with previous laboratory modules, storage partitioning, mounting, and access permissions are executed on **Ubuntu Server 22.04 LTS**.

---

## 1. Overview & Objectives
The purpose of this laboratory exercise is to configure and manage storage disks, partition tables, file systems, mount points, and granular multi-user access permissions in Linux.

**Key Objectives:**
- Identify and inspect block storage devices (`lsblk`).
- Partition virtual disks using `fdisk`.
- Format partitions with the `ext4` filesystem (`mkfs.ext4`).
- Mount filesystems to designated directory mount points (`/mnt/data`, `/projectdata`).
- Configure directory ownership and permission modes (`chmod 770` vs `chmod 775`, `chown root:facultygrp`).
- Verify multi-user role-based access control (RBAC) boundaries using `faculty2` and `student4`.

---

## 2. Part 2: Guided Lab – 5 GB Storage Allocation

### A. Disk Identification & Partitioning
1. **Detect Attached Virtual Disk:**
   ```bash
   lsblk
   # Identified new 5 GB virtual disk as /dev/sdb
   ```

2. **Partition `/dev/sdb` via `fdisk`:**
   ```bash
   sudo fdisk /dev/sdb
   # Command: n (new partition)
   # Partition type: p (primary)
   # Partition number: 1
   # First sector: 2048 (default)
   # Last sector: +5G / default (full disk)
   # Command: w (write partition table to disk)
   ```

3. **Format with ext4 Filesystem:**
   ```bash
   sudo mkfs.ext4 /dev/sdb1
   ```

### B. Mount Point & Directory Permissions
1. **Create Mount Point & Mount Filesystem:**
   ```bash
   sudo mkdir -p /mnt/data
   sudo mount /dev/sdb1 /mnt/data
   ```

2. **Verify Mount via `lsblk`:**
   ```bash
   lsblk
   # /dev/sdb1 mounted on /mnt/data (SIZE: 5G, TYPE: part)
   ```

3. **Assign Group Ownership & Permissions (`770`):**
   ```bash
   sudo chown root:facultygrp /mnt/data
   sudo chmod 770 /mnt/data
   ls -ld /mnt/data
   # Output: drwxrwx--- 3 root facultygrp 4096 /mnt/data
   ```

### C. Access Control Verification
1. **Faculty Account (`faculty2`) – Write Access Test:**
   ```bash
   su - faculty2
   touch /mnt/data/faculty_file.txt
   ls -l /mnt/data
   # Result: File created successfully. Access ALLOWED.
   exit
   ```

2. **Student Account (`student4`) – Write Restriction Test:**
   ```bash
   su - student4
   touch /mnt/data/student_file.txt
   # Result: touch: cannot touch '/mnt/data/student_file.txt': Permission denied. Access DENIED.
   exit
   ```

---

## 3. Part 4: Student Exercise – 10 GB Project Storage

### A. Disk Identification & Partitioning
1. **Detect Attached Virtual Disk:**
   ```bash
   lsblk
   # Identified new 10 GB virtual disk as /dev/sdc
   ```

2. **Partition `/dev/sdc` via `fdisk`:**
   ```bash
   sudo fdisk /dev/sdc
   # Command: n (new partition)
   # Partition type: p (primary)
   # Partition number: 1
   # First sector: 2048 (default)
   # Last sector: +10G / default (full disk)
   # Command: w (write partition table to disk)
   ```

3. **Format with ext4 Filesystem:**
   ```bash
   sudo mkfs.ext4 /dev/sdc1
   ```

### B. Mount Point & Directory Permissions
1. **Create Mount Point & Mount Filesystem:**
   ```bash
   sudo mkdir -p /projectdata
   sudo mount /dev/sdc1 /projectdata
   ```

2. **Verify Mount via `lsblk`:**
   ```bash
   lsblk
   # /dev/sdc1 mounted on /projectdata (SIZE: 10G, TYPE: part)
   ```

3. **Assign Group Ownership & Permissions (`775`):**
   ```bash
   sudo chown root:facultygrp /projectdata
   sudo chmod 775 /projectdata
   ls -ld /projectdata
   # Output: drwxrwxr-x 3 root facultygrp 4096 /projectdata
   ```

### C. Access Control Verification
1. **Faculty Account (`faculty2`) – Full Read/Write Test:**
   ```bash
   su - faculty2
   echo "Faculty Project Draft" > /projectdata/project_plan.txt
   # Result: File created and written successfully. Access ALLOWED.
   exit
   ```

2. **Student Account (`student4`) – Read-Only Test:**
   ```bash
   su - student4
   # Test Read:
   cat /projectdata/project_plan.txt
   # Output: Faculty Project Draft (Read ALLOWED)

   # Test Write/Modify:
   touch /projectdata/student_edit.txt
   # Result: touch: cannot touch '/projectdata/student_edit.txt': Permission denied (Write DENIED)
   exit
   ```

---

## 4. Verification Matrix & Results

| Account | Group | Target Path | Mount Device | Mode | Operation Attempted | Result | Status |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- | :---: |
| `faculty2` | `facultygrp` | `/mnt/data` | `/dev/sdb1` | `770` | Create file (`touch`) | Created `faculty_file.txt` | ✅ Allowed |
| `student4` | `studentgrp` | `/mnt/data` | `/dev/sdb1` | `770` | Create file (`touch`) | Permission denied | ❌ Denied |
| `faculty2` | `facultygrp` | `/projectdata` | `/dev/sdc1` | `775` | Write file (`echo >`) | Created `project_plan.txt` | ✅ Allowed |
| `student4` | `studentgrp` | `/projectdata` | `/dev/sdc1` | `775` | Read file (`cat`) | Output displayed | ✅ Allowed |
| `student4` | `studentgrp` | `/projectdata` | `/dev/sdc1` | `775` | Create file (`touch`) | Permission denied | ❌ Denied |

---

## 5. Key Concepts & Permissions Reference

| Octal Value | Symbolic Notation | Target Audience | Description & Use Case |
| :--- | :--- | :--- | :--- |
| `770` | `drwxrwx---` | Owner & Group Only | Complete isolation: owner and group have full read, write, execute; others have zero access. Used for confidential departmental assets (`/mnt/data`). |
| `775` | `drwxrwxr-x` | Public / Read-Only Others | Shared collaboration: owner and group have full read, write, execute; others have read and execute rights. Used for student-accessible project drafts (`/projectdata`). |

---

## 6. Deliverables
- **Lab Notes**: [lab_notes.md](file:///d:/it123-labs/Week4/lab_notes.md)
- **Formal Lab Report**: [IT123A_LabPerf_Patanao&Surbano.pdf](file:///d:/it123-labs/Week4/IT123A_LabPerf_Patanao&Surbano.pdf)
