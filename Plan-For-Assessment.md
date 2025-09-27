# SYS-255 Recovery Plan — Labs 1 to 5

``` 
# 🖧 SYS255 Lab Network (Detailed ASCII Diagram)

                              ┌─────────────────────────────┐
                              │         FIREWALL01          │
                              │ Hostname: FIREWALL01        │
                              │ IP: 10.0.5.2                │
                              │ Services: Firewall / Router │
                              └───────────────┬─────────────┘
                                              │
                                              │ "Cable" (Internal Network 10.0.5.0/24)
                                              │
      ┌─────────────────────────────┬─────────┼───────────┬─────────────────────────────┐
      │                             │         │           │                             │

┌──────────────────────────┐  ┌──────────────────────────┐  ┌──────────────────────────┐
│          AD01            │  │         DHCP01           │  │          WKS01           │
│ Hostname: AD01           │  │ Hostname: DHCP01         │  │ Hostname: WKS01          │
│ IP: 10.0.5.5             │  │ IP: 10.0.5.3             │  │ IP: DHCP Assigned        │
│ Role: Domain Controller  │  │ Role: DHCP Server        │  │ Role: Workstation Client │
│ Services: AD DS, DNS     │  │ Services: DHCP           │  │ Services: User Access    │
│ Domain: logan.local      │  │                          │  │ Domain: logan.local      │
└──────────────────────────┘  └──────────────────────────┘  └──────────────────────────┘

Generated using ChatGPT With all the data to make the ascii diagram.
```
---
## ✅ Lab 1: Environment Setup
**Goal:** Build the foundation (VMs, networking, server install).

### To Do
- [ ] Create base **Windows Server VM** (Domain Controller).
- [ ] Create base **Windows Workstation VM** (Windows 10/11).
- [ ] Configure networking:
  - [ ] Assign static IP to Server (e.g. `192.168.1.10`).
  - [ ] Set Workstation DNS → Server’s IP.
  - [ ] Verify VMs can ping each other.
- [ ] Update both machines with Windows Updates.
- [ ] Take a **snapshot/backup** before moving on.

**Things to Remember**
- DNS must point to the DC for domain join to work.
- Keep VMs on the same internal network.

---

## ✅ Lab 2: Domain Services
**Goal:** Promote the server to a domain controller.

### To Do
- [ ] Install **Active Directory Domain Services** role.
- [ ] Promote the server to a new domain:  
  - Example: `lab.local`
- [ ] Reboot the DC after promotion.
- [ ] Verify AD DS and DNS services are running.
- [ ] Join the workstation (`WKS01`) to the domain.

**Commands**
```powershell
Install-WindowsFeature AD-Domain-Services
# Join workstation to domain
Add-Computer –DomainName lab.local –Restart
```
# Windows Server Labs - DHCP and Group Policy

## Lab 3: DHCP / Networking

**Goal:** Provide automatic IPs to clients.

### To Do
* Install **DHCP Server** role on the DC
* Configure a scope (e.g. `192.168.1.100`–`192.168.1.200`)
* Authorize the DHCP server in AD
* Release/renew IP on WKS01 → confirm DHCP works

### Commands
```
ipconfig /release
ipconfig /renew
ipconfig /all
```

### Things to Remember
* Without authorization, DHCP won't serve addresses
* Confirm the lease time setting

---

## Lab 4: More Services & Prep

**Goal:** Expand directory objects and prepare structure for Group Policy.

### To Do
* Open **Active Directory Users and Computers**
* Create OU structure:
  * SYS255
    * Accounts
    * Computers
    * Groups
* Create users: `Alice`, `Bob`, `Charlie`
* Move `WKS01` into `SYS255\Computers`
* Create security group `custom-desktop`:
  * Members: Alice + Bob (not Charlie)

### Things to Remember
* Use OUs to separate your lab objects from defaults
* Best practice: use clear naming for groups (e.g. `Dept_RW_ACL`)

---

## Lab 5: ADDS / Group Policy

**Goal:** Apply user & computer policies with GPOs.

### To Do

#### 1. User Policy
* Create GPO `sys255-desktop`
* Link to SYS255 OU
* Edit GPO → Enable **Remove Recycle Bin Icon**
* Security filter:
  * Add `custom-desktop`
  * Remove `Authenticated Users`

#### 2. Computer Policy
* Create GPO `DisableLastLogin`
* Link to `SYS255\Computers` OU
* Edit GPO → Enable **Do not display last user name**
* Filter → Apply only to **Domain Computers**

#### 3. Test Policies
* Login to `WKS01` as Alice → confirm no Recycle Bin
* Run the following commands:
```
gpupdate /force
gpresult /r
gpresult /scope computer /r
```
* Verify DisableLastLogin → sign out and check login screen
---

