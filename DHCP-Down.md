## What to do when dhcp stolen
# Pre-Requisites

* File Server should already be domain-joined to the AD.

* Static IP must be configured on the File Server.

* Ensure both the FS and AD server have proper time sync and DNS resolution.

* Logged in with a Domain Admin or equivalent.

# Steps
* Go and install dhcp server role to FS01 and then server manager tools to the AD
* Then go into the dhcp manager and add the scope and the tools for DNS and Router to get a gateway and DNS
* Release then Renew

This was much more simple than it seemed and I had lots of problems for something that took like 4 steps.