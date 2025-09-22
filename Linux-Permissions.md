# Tech Journal: Linux File Permissions

## Creating Users and Groups

### Example Commands
```bash
# Create users
sudo useradd alice
sudo useradd bob
sudo useradd charlie

# Create groups
sudo groupadd Marketing
sudo groupadd Management

# Add users to groups
sudo usermod -aG Marketing bob
sudo usermod -aG Marketing charlie
sudo usermod -aG Management alice
Permissions are represented as:

r → read

w → write (modify)

x → execute (or access for directories)