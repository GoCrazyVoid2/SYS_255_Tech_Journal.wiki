# Apache Installation and Firewall Configuration - Tech Log

## Overview
This log documents the process of installing and configuring Apache (`httpd`) on **web01-yourname**, including firewall setup for HTTP and HTTPS traffic.

## Steps Taken

### 1. Installed Apache web server
```bash
sudo dnf install httpd -y
```

### 2. Enabled and started the Apache service
```bash
sudo systemctl enable httpd
sudo systemctl start httpd
```

### 3. Added firewall rules for web traffic
```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
```

### 4. Verified firewall configuration
```bash
firewall-cmd --list-all
```

### 5. Tested Apache in browser using hostname
```
http://web01-yourname
```