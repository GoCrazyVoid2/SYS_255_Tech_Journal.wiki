# Tech Journal – ADDS / Group Policy Lab
---

## Steps I Took
1. Opened **Active Directory Users and Computers**  
2. Created OU: `SYS255` with child OUs:
   - Accounts
   - Computers
   - Groups
3. Created users: **Alice**, **Bob**, and **Charlie**  
4. Moved `WKS01` into `SYS255\Computers`
5. Created group: `custom-desktop`  
   - Added Alice + Bob
6. Made a User GPO: `sys255-desktop`
   - Applied only to `custom-desktop` group
   - Removed **Authenticated Users** from filter
   - Removed Recycling Bin
7. Made a Computer GPO: `DisableLastLogin`
   - Applied to **Domain Computers**
   - Enabled the policy that stops you from seeing who last logged in

---

## Important Commands
```bash
# Update and reapply policies
gpupdate /force

# Show applied policies for user
gpresult /r

# Show applied policies for computer
gpresult /scope computer /r
```
# Things to Remember

* USER settings apply at login.

* COMPUTER settings apply at boot.

* GPO filters: remove Authenticated Users if you want to target only specific groups.

* Always Run as Administrator for gpupdate/gpresult on the workstation.
