# LAB 04
# Lab 04 | DHCP

## Overview
In this lab, I set up a DHCP server on a Rocky Linux box to handle DHCP requests. This was my first time configuring DHCP in practice. While I knew the basics before, this lab gave me a deeper understanding of how DHCP works.

---

## Steps in Lab 04

### Step 1 | Installing PuTTY
1. Turn off Internet Explorer Enhanced Security Configuration (IE ESC) on AD01:
   - Go to **Local Server → IE Enhanced Security Configuration**.
   - Set both options to **Off**.
2. Install **PuTTY** via Internet Explorer.

---

### Step 2 | Configuring DHCP

**Install DHCP server package:**
```bash
sudo yum update -y
sudo yum install dhcp-server -y

sudo -i
cd /etc/dhcp/
cp dhcpd.conf dhcpd.conf.bak
vi dhcpd.conf

# Global settings
default-lease-time 3600;
max-lease-time 14400;

sudo systemctl start dhcpd
sudo systemctl status dhcpd     # Check for errors
cat /etc/dhcp/dhcpd.conf        # Verify syntax
sudo systemctl enable dhcpd
sudo systemctl is-enabled dhcpd

firewall-cmd --list-all
firewall-cmd --add-service=dhcp --permanent
firewall-cmd --reload
firewall-cmd --list-all  # Verify DHCP service is added

