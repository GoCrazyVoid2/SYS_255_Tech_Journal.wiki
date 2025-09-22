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
```
# Global settings
```
default-lease-time 3600;
max-lease-time 14400;
```
# Starting DHCP services
```
sudo systemctl start dhcpd
sudo systemctl status dhcpd    
```
# Firewall
```
firewall-cmd --list-all
firewall-cmd --add-service=dhcp --permanent
firewall-cmd --reload
firewall-cmd --list-all
```
# Exploring 3 Additional DHCP Items and Wireshark Analysis

## 1. DHCP NAK (Negative Acknowledgement)
- **Description:** Sent by a DHCP server when a client requests an IP that is invalid or already in use.  
- **Wireshark Analysis:**  
  - **Packet Type:** DHCP NAK  
  - **Source IP:** DHCP server  
  - **Destination MAC/IP:** Client  
  - **Purpose:** Informs the client that the requested IP cannot be assigned and prompts it to restart the DHCP process.

---

## 2. DHCP Release
- **Description:** Sent by a client to the DHCP server to release its IP address when it no longer needs it.  
- **Wireshark Analysis:**  
  - **Packet Type:** DHCP Release  
  - **Source IP:** Client's current IP  
  - **Destination IP:** DHCP server  
  - **Purpose:** Frees up the IP address in the DHCP server’s pool for future use.

---

## 3. DHCP Inform
- **Description:** Sent by a client that already has an IP address (e.g., static) to request additional configuration information from the DHCP server, like DNS or gateway settings.  
- **Wireshark Analysis:**  
  - **Packet Type:** DHCP Inform  
  - **Source IP:** Client  
  - **Destination IP:** DHCP server  
  - **Purpose:** Allows clients to receive optional network parameters without changing their IP assignment.

---

> These DHCP messages go beyond the basic handshake, helping manage IP address conflicts, releases, and additional configuration dynamically. Wireshark allows you to capture and analyze these specialized packets to understand server-client interactions.
