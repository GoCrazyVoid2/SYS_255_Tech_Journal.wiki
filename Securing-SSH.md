## Use these commands to change perms

* sudo nano /etc/ssh/sshd_config

* get the line with "PermitRootLogin" and get rid of the # and make it say no right after

* After you did this save everything and quit then restart the sshd by typing
``` 
sudo systemctl restart sshd

```
wthge