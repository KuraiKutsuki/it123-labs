# IT 123 – Week 5 Laboratory Notes
## System Initialization and Service Management (Ubuntu Server)

> **Status:** Prepared on 2026-10-11 as a source-based command reference. This activity was previously skipped. The commands below have not been executed or verified as part of preparing this file, and no Week 5 screenshots or terminal logs have been collected.
>
> **Scope:** Ubuntu Server only, following the professor's instruction as reported by the student. The optional Windows exercise is omitted.

---

## 1. Source, Objectives, and Deliverable

Source: `IT 123 – Week 5 Laboratory Guide.txt`, Parts 1–3 and Part 5.

The guide covers the Linux boot process, systemd targets, service management, and service troubleshooting with logs. It assumes the Ubuntu VM from Week 2, administrative access, and an installed service such as OpenSSH.

The deliverable states **no graded report this week**. GitHub outputs under `Week5/` are marked **optional**, with `week5_notes.md` specified for commands and short explanations, plus screenshots/terminal logs.

These are planned/reference commands rather than a record of commands already used. Administrative login details are kept in the separate local project account reference.

## 2. Part 1 – Exploring the Boot Process

| Command from the guide | Short explanation |
| --- | --- |
| `systemctl get-default` | Show the default boot target; the guide says it usually shows `multi-user.target`. |
| `systemctl list-units --type=target` | List targets as instructed in the guide. |
| `sudo systemctl isolate rescue.target` | Switch to rescue mode for the guide's maintenance-mode example. |
| `sudo systemctl isolate multi-user.target` | Return to normal multi-user mode. |

No observed boot-target results have been recorded.

## 3. Part 2 – Service Management

Independent commands printed together in the source have been separated onto individual lines. Their order and arguments are preserved.

```bash
systemctl list-units --type=service --state=running
systemctl status ssh
sudo systemctl start ssh
sudo systemctl stop ssh
sudo systemctl restart ssh
sudo systemctl enable ssh
sudo systemctl disable ssh
systemctl is-enabled ssh
```

| Command / operation | Short explanation |
| --- | --- |
| List running services | Show currently running service units. |
| `systemctl status ssh` | Inspect the SSH service status. |
| `start`, `stop`, `restart` | Practice changing the SSH service's running state. |
| `enable`, `disable` | Practice changing whether SSH is enabled at boot. |
| `systemctl is-enabled ssh` | Check the enabled state after the preceding commands. |

No service state or enabled-state output has been recorded.

## 4. Part 3 – Troubleshooting Services

```bash
sudo systemctl stop ssh
systemctl status ssh
journalctl -u ssh --since "5 minutes ago"
sudo systemctl start ssh
```

1. Stop SSH as directed by the guide's troubleshooting example.
2. Inspect its status. The guide says to look for `Active: inactive (dead)`; this is an expected result, not an observed result here.
3. Inspect the SSH journal for the previous five minutes.
4. Start SSH again, as specified by the guide.

No troubleshooting output has been collected, and no failure/recovery claim is made.

## 5. Part 5 – Student Exercise: Apache and FTP Services

### A. Install the Services

Source commands, separated for readability:

```bash
sudo apt update
sudo apt install apache2 vsftpd -y
```

The first updates package information; the second installs the services named in the exercise.

### B. Configure Startup Behavior

The exercise states that Apache must start automatically at boot and vsftpd must be disabled at boot but available to start manually. The following commands are **task-derived, not printed verbatim for these services**: they apply the exact `systemctl enable`, `disable`, and `start` patterns taught in Part 2 to the service names specified in Part 5.

```bash
sudo systemctl enable apache2
sudo systemctl disable vsftpd
sudo systemctl start vsftpd
```

- Enable Apache at boot.
- Disable vsftpd at boot.
- Start vsftpd manually to carry out the manual-start portion of the task.

### C. Reboot and Verify

Reboot the VM as instructed in Part 5. Then run the two source verification commands separately:

```bash
systemctl is-enabled apache2
systemctl is-enabled vsftpd
```

| Service | Expected enabled state in the guide | Actual result |
| --- | --- | --- |
| `apache2` | `enabled` | Not yet recorded |
| `vsftpd` | `disabled` | Not yet recorded |

## 6. Documentation Checkpoints

The guide requests screenshots/command outputs for service installation, enable/disable configuration, and verification. Suggested captures use those existing steps only.

| When to capture | What should be visible | Suggested caption, subject to actual results |
| --- | --- | --- |
| After service installation | Installation command and its actual output | Apache and vsftpd installation result. |
| After startup configuration | Enable/disable commands and their actual output | Startup configuration for Apache and vsftpd. |
| After the manual-start command | Command and its actual output | Manual-start command for vsftpd. |
| After reboot and both enabled-state checks | Both commands and returned states | Post-reboot enabled-state verification for Apache and vsftpd. |

No screenshots have been added. Revise captions to match observed results before using them in documentation; command entry alone does not prove a successful service operation.

## 7. Remaining Work

- [ ] Perform the Ubuntu activity from the original weekly guide.
- [ ] Record actual outputs and any encountered issues.
- [ ] Capture the exercise documentation requested by the guide.
- [ ] Confirm the expected enabled states after reboot.
- [ ] Commit/push the optional Week5 outputs if the student chooses to do so.

Preparing this notes file does not mark the Week 5 lab as completed or submitted.
