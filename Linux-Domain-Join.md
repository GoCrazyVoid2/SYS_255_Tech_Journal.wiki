# Linux Domain Join

## Steps Taken

### 1. Installed required packages
```bash
sudo dnf install realmd samba samba-common oddjob oddjob-mkhomedir sssd -y
```

### 2. Verified domain discovery
```bash
realm discover yourdomain.local
```

### 3. Joined the domain
```bash
sudo realm join --user=your-admin@yourdomain.local yourdomain.local
```

### 4. Confirmed domain connection
```bash
realm list
```

### 5. Logged in with a domain account to test
```bash
ssh your-domain-user@web01-yourname
id
whoami
pwd
```