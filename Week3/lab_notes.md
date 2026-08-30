# IT 123 – Week 3 Laboratory Notes
## User and Group Management in Linux (Ubuntu Server)

> **Note:** As instructed, this laboratory focuses exclusively on **Ubuntu Server**.

---

## 1. Overview & Objectives
The purpose of this laboratory is to master user, group, and permissions management in a Linux server environment using Ubuntu Server 22.04 LTS.

**Key Objectives:**
- Create and modify user accounts with administrative tools (`adduser`, `usermod`).
- Create user groups and assign members (`groupadd`, `usermod -aG`).
- Configure directory ownership and access permissions (`chown`, `chmod`).
- Test and verify security boundaries through multi-user privilege testing.

---

## 2. Guided Lab: User & Group Setup

### A. User & Group Creation
1. **Create User `student2`:**
   ```bash
   sudo adduser student2
   # Configured password: User@123
   ```
2. **Modify User Account Comment:**
   ```bash
   sudo usermod -c "Test account for Week 3 Lab" student2
   ```
3. **Create Group `labusers` & Assign User:**
   ```bash
   sudo groupadd labusers
   sudo usermod -aG labusers student2
   ```

### B. Directory Permissions & Verification
1. **Create `/labdata` Directory & Assign Group Ownership:**
   ```bash
   sudo mkdir /labdata
   sudo chown root:labusers /labdata
   sudo chmod 770 /labdata
   ```
2. **Test Initial Access (Read & Write Allowed):**
   ```bash
   su - student2
   cd /labdata
   touch testfile.txt   # Succeeded (770 gives group rwx permissions)
   exit
   ```
3. **Modify Permissions to Read-Only (`750`):**
   ```bash
   sudo chmod 750 /labdata
   ```
4. **Test Modified Access (Write Denied):**
   ```bash
   su - student2
   cd /labdata
   touch test2.txt      # Result: Permission denied (Read-only access verified)
   exit
   ```

---

## 3. Student Exercise: Role-Based Access Control (RBAC)

### A. Scenario Summary
Implementing access control for a university lab environment separating **Faculty** and **Student** resources.

| Role | Username | Group | Target Directory | Assigned Permissions | Mode |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Faculty** | `faculty2` | `facultygrp` | `/facultydata` | Read & Write (`rwxrwx---`) | `770` |
| **Student** | `student4` | `studentgrp` | `/studentdata` | Read-Only (`rwxr-x---`) | `750` |

---

### B. Implementation Commands

1. **Create Users:**
   ```bash
   sudo adduser faculty2
   sudo adduser student4
   ```

2. **Create Groups:**
   ```bash
   sudo groupadd facultygrp
   sudo groupadd studentgrp
   ```

3. **Assign Users to Groups:**
   ```bash
   sudo usermod -aG facultygrp faculty2
   sudo usermod -aG studentgrp student4
   ```

4. **Create Directories and Configure Access:**
   ```bash
   # Faculty Data Directory (Read/Write for facultygrp)
   sudo mkdir /facultydata
   sudo chown root:facultygrp /facultydata
   sudo chmod 770 /facultydata

   # Student Data Directory (Read-Only for studentgrp)
   sudo mkdir /studentdata
   sudo chown root:studentgrp /studentdata
   sudo chmod 750 /studentdata
   ```

---

## 4. Verification Matrix & Results

| User Account | Target Directory | Action Attempted | Expected Result | Verified Result |
| :--- | :--- | :--- | :--- | :--- |
| `faculty2` | `/facultydata` | Enter directory & create file (`touch`) | **Allowed** | ✅ Success |
| `faculty2` | `/studentdata` | Enter directory (`cd`) | **Denied** | ❌ Permission denied |
| `student4` | `/studentdata` | Enter directory (`cd`) | **Allowed** | ✅ Success |
| `student4` | `/studentdata` | Create file (`touch`) | **Denied** | ❌ Permission denied (Read-only) |
| `student4` | `/facultydata` | Enter directory (`cd`) | **Denied** | ❌ Permission denied |

---

## 5. Linux Permissions Reference

| Octal Value | Binary / Symbolic | Description |
| :--- | :--- | :--- |
| `770` | `rwxrwx---` | Owner: Full (`rwx`) \| Group: Full (`rwx`) \| Others: None (`---`) |
| `750` | `rwxr-x---` | Owner: Full (`rwx`) \| Group: Read & Execute (`r-x`) \| Others: None (`---`) |

---

## 6. Deliverables
- **Lab Notes**: [lab_notes.md](file:///d:/it123-labs/Week3/lab_notes.md)
- **Full Lab Report**: [Lab_Week3.pdf](file:///d:/it123-labs/Week3/Lab_Week3.pdf) (Submitted to BU LMS)
