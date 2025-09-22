# Tech Journal: Linux File Permissions

## Creating Users and Groups
In Linux, we can organize permissions using **users** and **groups**.

- A **user** is an account that owns files and runs processes.  
- A **group** is a collection of users who share certain permissions.  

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
