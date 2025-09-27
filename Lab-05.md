# Tech Journal – ADDS / Group Policy Lab

## Objectives
- Create an Organizational Unit (OU) in the domain
- Add Accounts, Computers, and Groups inside the OU
- Create and apply Group Policy Objects (GPOs) for Users and Computers
- Test policies on WKS01 (lab workstation)

---

## Steps I Took
1. Opened **Active Directory Users and Computers**  
2. Created OU: `SYS255` with child OUs:
   - Accounts
   - Computers
   - Groups
3. Created users: **Alice**, **Bob**, and **Charlie**  
   - (Skipped “force password change at login” for the lab)
4. Moved `WKS01` into `SYS255\Computers`
5. Created group: `custom-desktop`  
   - Added Alice + Bob (Charlie was left out)
6. Made a User GPO: `sys255-desktop`
   - Applied only to `custom-desktop` group
   - Removed **Authenticated Users** from filter
   - Edited policy: **Remove Recycle Bin Icon**
7. Made a Computer GPO: `DisableLastLogin`
   - Applied to **Domain Computers**
   - Enabled “Do not display last user name”

---

## Important Commands
```bash
# Update and reapply policies
gpupdate /force

# Show applied policies for user
gpresult /r

# Show applied policies for computer
gpresult /scope computer /r
