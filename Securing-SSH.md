### Securing SSH

### 1. Edit the SSH Configuration File

```bash
sudo vi /etc/ssh/sshd_config
2. Modify the PermitRootLogin Directive
Locate the line containing PermitRootLogin and set it to no:

text
Copy code
PermitRootLogin no
Note: If the line is commented out (starts with #), remove the #.

3. Restart the SSH Service
Apply changes:

bash
Copy code
sudo systemctl restart sshd
By default, Rocky Linux disables root login over SSH. If needed temporarily for troubleshooting, you can set PermitRootLogin yes, but remember to revert it for security.

Reference: JumpCloud: How to Configure Secure SSH Server on Rocky Linux

📝 Understanding /var/log/btmp vs journalctl -u sshd
/var/log/btmp
Purpose: Records all failed login attempts, including SSH.

Usage: View failed logins with:

bash
Copy code
sudo lastb
Helps identify unauthorized login attempts.

journalctl -u sshd
Purpose: Retrieves all SSH daemon logs from the systemd journal.

Usage: View SSH-related logs:

bash
Copy code
sudo journalctl -u sshd
Includes successful logins, failed logins, session openings, and SSH events.

Key Differences
Feature	/var/log/btmp	journalctl -u sshd
Format	Binary file	Human-readable text
Scope	Failed login attempts only	All SSH activities
Accessibility	Use lastb command	Use journalctl command