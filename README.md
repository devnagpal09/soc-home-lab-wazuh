# SOC Home Lab with Wazuh

**Status:** Phase 1–3 complete

## Goal
Build a small home SOC lab, simulate basic attacks, and investigate the alerts in a SIEM.

## Lab setup
- **Wazuh server 4.14.11** (OVA) running in VirtualBox, stored on an external SSD
- **Kali Linux 2025.2** (attacker machine) with the Wazuh agent enrolled
- **Ubuntu Server 26.04 LTS** (victim machine) with the Wazuh agent enrolled and OpenSSH running
- Network: private Host-only network (192.168.56.0/24) for the lab, plus a NAT adapter on each VM for internet access and updates

![VirtualBox VMs](screenshots/01-virtualbox-vms.png)
![Wazuh VM network](screenshots/02-wazuh-console-ip.png)
![Kali network test](screenshots/03-kali-network-test.png)

## Phase 1: Lab setup and first detections (complete)
1. Imported the Wazuh OVA and set the VM to use 4 CPUs and 6 GB of RAM.
2. Configured the Host-only and NAT adapters for the Wazuh and Kali VMs.
3. Enrolled Kali as agent `kali-lab` and confirmed it showed as **active** in the dashboard.
4. Triggered failed and successful `sudo` logins on Kali and looked at the alerts in Threat Hunting.

![Agent active](screenshots/04-agent-active.png)

### Findings
Wazuh detected the failed logins within about a minute and mapped them to MITRE ATT&CK.

| Event | Rule ID | Level |
|---|---|---|
| unix_chkpwd: Password check failed | 5557 | 5 |
| PAM: User login failed | 5503 | 5 |
| Successful sudo to ROOT executed | 5402 | 3 |

- Rule 5557 maps to MITRE ATT&CK **T1110.001 (Password Guessing)**, tactic Credential Access.
- In a 24-hour window the dashboard showed 59 alerts, 9 authentication failures and 14 authentication successes, with no alerts at level 12 or above.

![Failed login events](screenshots/05-failed.png)
![Alert details for rule 5557](screenshots/07-rule-details.png)
![Dashboard overview](screenshots/06-dashboard-overview.png)

## Phase 2: Ubuntu victim machine (complete)
- Installed Ubuntu Server 26.04 LTS as a second VM, on the same Host-only network, with OpenSSH enabled.
- Enrolled it as Wazuh agent `ubuntu-target` and confirmed both agents showed as **active**.

![Both agents active](screenshots/08-two-agents-active.png)

## Phase 3: Simulated attacks and alert investigation (complete)

### Port scan
Ran an Nmap scan from Kali against the Ubuntu target.

```
nmap -sV 192.168.56.103
```

Only port 22 (SSH) was open. The scan itself did not trigger a network-based alert in Wazuh, because this setup monitors host activity (logs, file changes) rather than inspecting network traffic directly. Wazuh's own periodic rootcheck (rule 510) was running in the background at the same time.

![Nmap scan](screenshots/09-nmap-scan.png)
![Events around the scan](screenshots/10-nmap-events.png)

### SSH brute-force
Attempted several failed SSH logins against Ubuntu from Kali, followed by one successful login.

| Event | Rule ID | Level |
|---|---|---|
| sshd: authentication failed | 5760 | 5 |
| syslog: User missed the password more than one time | 2502 | **10** |
| sshd: authentication success | 5715 | 3 |

Rule 2502 maps to MITRE ATT&CK **T1110 (Brute Force)**, tactic Credential Access, and is a clear escalation from individual failed logins to a flagged brute-force pattern.

![SSH brute-force events](screenshots/11-bruteforce-events.png)
![Brute-force alert detail (rule 2502)](screenshots/12-ssh-bruteforce-alert.png)

### File integrity monitoring (FIM)
Added `syscheck` monitoring for `/home/labuser`, then created and modified a test file.

| Event | Rule ID | Level |
|---|---|---|
| File added to the system | 554 | 5 |
| Integrity checksum changed | 550 | 7 |

![File integrity alerts](screenshots/13-file-inegrity-alert.png)

## What I learned
- How to read a Wazuh alert end to end: raw log, rule ID, level, and MITRE mapping.
- A plain Nmap scan doesn't trigger an alert by default, because Wazuh is host-based rather than network-based; a NIDS or a Suricata integration would be needed to catch the scan itself.
- Wazuh escalates repeated SSH failures into a dedicated brute-force rule (2502, level 10) rather than just logging each failure separately.
- File integrity monitoring needs the directory added to `ossec.conf` before it will watch it, and both additions and edits are logged as separate rules.
- Running a large download and a VM on the same external USB drive at once caused disk I/O errors and an aborted VM. Keeping them separate fixed it.
- After changing a Linux hostname, `/etc/hosts` must also be updated, or `sudo` shows a resolve warning.

## Next steps
- Add a network-based detection (e.g. Suricata) to catch the port scan itself.
- Try a web attack against a simple vulnerable app and investigate the alerts.
- Add a Windows target with Sysmon for a more realistic enterprise log source.
