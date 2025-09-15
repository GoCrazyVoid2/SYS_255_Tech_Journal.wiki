# Important commands/Instructions
(for most of these use either sudo -i or just sudo before it)
* Nmtui
* adduser logan + passwd logan (sets up account)
* usermod -aG wheel logan (adds account to the wheel group)
* ssh (this lets you login remotely)

# Important Info
* When searching with cat you can use | grep and whatever word you want to look for to make it filtered to what you want.
* whoami can also be used in linux


# Some fun commands that are somewhat helpful
* Nano for text editing (I much prefer this over vim to be honest)
* yes "_" repeats text for however long until you press ctrl z
* factor # lets you factor a number into its prime factors for example factor 10 displays 2 5
* History this shows you the list of commands you have done
* groups shows the groups the current user you are on is assigned to

## How to set up a static ip 
# Setting a Static IP on CentOS

1. List Network Interfaces
Log in as root and run the following command to see all network interfaces:
ip addr list
- If you have only one network card installed, select the interface not named 'lo' (the loopback device).
- If multiple interfaces exist, check the IP addresses to choose the correct one.
- Example device: enp0s3

2. Backup the Network Interface Configuration File
Create a backup of the configuration file (replace enp0s3 if your interface has a different name):
cp /etc/sysconfig/network-scripts/ifcfg-enp0s3 /etc/sysconfig/network-scripts/ifcfg-enp0s3.BAK

3. Edit the Configuration File
Open the file in your text editor:
vi /etc/sysconfig/network-scripts/ifcfg-enp0s3

4. Apply the Following Changes
Modify or add these lines:
NM_CONTROLLED="no"
BOOTPROTO=none
DEFROUTE=yes
PEERDNS=no
PEERROUTES=yes
IPV4_FAILURE_FATAL=yes

5. Add IP Address Information
Replace XXX.XXX.XXX.XXX with your network values:
IPADDR=XXX.XXX.XXX.XXX
NETMASK=XXX.XXX.XXX.XXX
BROADCAST=XXX.XXX.XXX.XXX

6. Add a Default Gateway
Add at the bottom of the file (replace XXX.XXX.XXX.XXX with your router IP):
GATEWAY=XXX.XXX.XXX.XXX

7. Repeat for Other Interfaces (Optional)
- Repeat for additional Ethernet devices, assigning a unique IP to each.

8. Restart the Network Service
Save the file and restart the network:
systemctl restart network
