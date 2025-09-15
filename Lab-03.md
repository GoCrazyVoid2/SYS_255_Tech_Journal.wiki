# Important commands/Instructions
(for most of these use either sudo -i or just sudo before it)
* Nmtui
* adduser logan + passwd logan (sets up account)
* usermod -aG wheel logan (adds account to the wheel group)
* ssh (this lets you login remotely)

# Some fun commands that are somewhat helpful
* Nano for text editing (I much prefer this over vim to be honest)
* yes "_" repeats text for however long until you press ctrl z
* factor # lets you factor a number into its prime factors for example factor 10 displays 2 5
* History this shows you the list of commands you have done
* groups shows the groups the current user you are on is assigned to

## How to set up a static ip 
To do this, log in as root and type the following command to get a list of all of your system's network interfaces:
ip addr list
If you have only one network card installed, it should be very easy to find out its name; just select the one not named lo (which is the loopback device). If you got more than one, having a look at the IP addresses of the different devices can help you choose the right one. In our example, the device is called enp0s3.
Next, make a backup of the network interface configuration file (change the enp0s3 part accordingly, if your network interface is named differently):
cp /etc/sysconfig/network-scripts/ifcfg-enp0s3/etc/sysconfig/network-scripts/ifcfg-enp0s3.BAK
When you are ready to proceed, open the following file in your favorite text editor by typing what is shown next:
vi /etc/sysconfig/network-scripts/ifcfg-enp0s3
Now, work down the file and apply the following changes:
NM_CONTROLLED="no"
BOOTPROTO=none
DEFROUTE=yes
PEERDNS=no
PEERROUTES=yes
IPV4_FAILURE_FATAL=yes
Now, add your IP information by customizing the values of XXX.XXX.XXX.XXX as required:
IPADDR=XXX.XXX.XXX.XXX
NETMASK= XXX.XXX.XXX.XXX
BROADCAST= XXX.XXX.XXX.XXX
We must now add a default gateway. Typically, this should be the address of your router. To do this, simply add a new line at the bottom of the file, as shown next, and customize the value as required:
GATEWAY=XXX.XXX.XXX.XXX
When ready, save and close the file before repeating this step for any remaining Ethernet devices that you want to make static. When doing this, remember to assign a different IP address to each device.
When finished, save and close this file before restarting your network service:
systemctl restart network
