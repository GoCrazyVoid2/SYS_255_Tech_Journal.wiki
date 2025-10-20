# Linux Domain Join - Tech Log

## Overview
This log documents the process of joining the Rocky Linux server **web01-yourname** to the Active Directory domain.

## Steps Taken
1. Installed required packages:
   ```bash
   sudo dnf install realmd samba samba-common oddjob oddjob-mkhomedir sssd -y
Verified domain discovery:

bash
Copy code
realm discover yourdomain.local
Joined the domain:

bash
Copy code
sudo realm join --user=your-admin@yourdomain.local yourdomain.local
Confirmed domain connection:

bash
Copy code
realm list
Logged in with a domain account to test:

bash
Copy code
ssh your-domain-user@web01-yourname
id
whoami
pwd