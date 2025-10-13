
## Steps
- Configured FS01:
  - Hostname: FS01-logan  
  - Domain: yourdomain.local  
  - IP: 10.0.5.8  
- Joined FS01 to the domain using `sconfig`
- Added File Services with RSAT on AD02
- Created OU structure and a group called **Sales-Users**
- Created users Alice and Bob, added Alice to **Sales-Users**
- Created a shared folder **\\FS01\Sales**
  - Gave Sales-Users full control
  - Removed Everyone permissions
- Tested access:
  - Alice can read/write
  - Bob cannot

---

## Group Policy
- Created GPO to map **S:** drive to `\\FS01\Sales`
- Applied it to **Sales-Users** group
- Verified with `gpupdate /force` and `gpresult /r`
- Confirmed **S:** drive appeared in File Explorer

---

## Reflection
This lab helped me learn how to manage a Server Core machine, use RSAT for remote admin, and apply Group Policy to automate drive mapping.  
It showed how domain management, permissions, and GPOs all connect in a Windows environment.
---
## Additional info

* Remote administration is one of the most important parts of managing Windows servers in an enterprise environment. Tools like RSAT (Remote Server Administration Tools) allow system admins to manage multiple servers from one console instead of logging into each server directly. This improves security because admins don’t need to enable the full GUI or RDP on every machine.

* Server Core versions of Windows Server are lightweight and use fewer resources, which makes them more secure and efficient. However, they require comfort with command-line tools like `sconfig`, PowerShell, and remote management.

* Group Policy is another key concept in this lab. It allows admins to apply settings automatically across many users or computers, like mapping network drives or enforcing security rules. Automating drive mapping for the Sales department is a small example of how Group Policy saves time and keeps configurations consistent across the network.