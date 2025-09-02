# Lab 01

## Important Commands/Important Steps
* Tracert
* set network 0 to WAN
* set network 1 to Named LAN
* Make sure to name the networks
* whoami
* hostname


```
How to set up WAN

Select 2 to Set interface IP Address
Select 1 to pick the WAN interface
Do not use DHCP for the WAN IPv4 address
Enter your Assigned WAN IP from the Network Assignments sheet in Canvas
You are using a 24 bit subnet mask
For the WAN, your upstream gateway is 10.0.17.2
Use the gateway as your IPv4 name server as well
We will not be using IPv6, respond no when asked about DHCP.
Press <ENTER> to bypass IPv6 configuration
Do not enable DHCP server on WAN
When asked about HTTP for the GUI, respond no (we want to use secure https)

```

## Important Reminders

* Make sure to restart firewall if during setup you cannot access webpages.
* When setting up the pfsense network make sure to allow private networks so it will run properly
* to get to ipv4 set up go into network and right click on properties on network until you can edit it.

'''
Your hostname/computer name should be set to wks01-yourfirstname.

Open File Explorer
Right-click on “This PC”
Click “Properties”
Click on “Change Settings”
Click “Change” next to “To rename this computer…”
Then type: wks01-yourfirstname
Check “firstname” to your real first name.

'''
