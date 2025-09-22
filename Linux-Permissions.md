# Tech Journal: Linux File Permissions

## Creating Users and Groups

### Commands and Important Info
```bash
# Create users
sudo useradd alice
sudo useradd bob
sudo useradd charlie

# Make Password

sudo passwd alice
sudo passwd bob
sudo passwd charlie

# Create groups
sudo groupadd Marketing
sudo groupadd Management

# Add users to groups
sudo usermod -aG Marketing bob
sudo usermod -aG Marketing charlie
sudo usermod -aG Management alice

# Give owner read/write but others can only read
chmod 640 newproducts.txt

# Make a directory accessible only to its group
chmod 770 ~/marketing


chown alice:marketing newproducts.txt

Permissions are represented as:

r = read
w = write
x = execute
'''

to check if things are set correctly do this
'''
# Check user group memberships
id alice
id bob
id charlie
id fred

# Check directory permissions
ls -ld /home/marketing /home/management

# Check file permissions
ls -l /home/marketing/newproducts.txt
ls -l /home/management/bobreview.txt

'''
