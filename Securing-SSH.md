## Use these commands to change perms

* sudo nano /etc/ssh/sshd_config

* get the line with "PermitRootLogin" and get rid of the # and make it say no right after

* After you did this save everything and quit then restart the sshd by typing
``` 
sudo systemctl restart sshd
```
Now you shouldnt be able to ssh into root
## describe the difference between /var/log/btmp and journalctl -u sshd.

`/var/log/btmp` is a binary log that records **only failed login attempts** from all services and is read with `lastb`. It’s ideal for quickly spotting brute-force attacks or repeated failures.  

`journalctl -u sshd` shows **all SSH activity**, including successes and failures, making it better for troubleshooting SSH issues but less efficient for spotting failed login patterns across the system.
