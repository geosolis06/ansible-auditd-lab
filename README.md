# ansible-auditd-lab

## Overview
This playbook configures **auditd** on an Ubuntu 24.x system using **Ansible**.  
Auditd is a Linux auditing system that tracks security-related events, helping system administrators monitor changes to critical files such as `/etc/passwd`.

## System Requirements
- **Operating System:** Ubuntu 24.x  
- **Ansible Version:** 2.16.3 or newer  
- **Dependencies:** Git, auditd

## Repository Structure
ansible-auditd-lab/
├── playbook.yml
└── README.md

## How to Use
To apply this configuration using `ansible-pull`:
```bash
sudo ansible-pull -U https://github.com/geosolis06/ansible-auditd-lab.git -i localhost, playbook.yml
-w /etc/passwd -p wa -k passwd_changes
GitHub Repo (ansible-auditd-lab)
       ↓ (ansible-pull)
Ubuntu VM ←→ auditd service ←→ /var/log/audit/audit.log
## Verification Steps
To confirm that auditd is running:
```bash
sudo systemctl status auditd
sudo auditctl -l
sudo ausearch -f /etc/passwd
## Troubleshooting Tips
- **Error: "command not found"** → Install Ansible with:
  ```bash
  sudo apt install ansible -y
sudo systemctl restart auditd
ansible-auditd-lab/
├── playbook.yml
└── README.md

