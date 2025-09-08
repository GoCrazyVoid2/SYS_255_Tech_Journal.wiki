# Lab 02
//Formatted using ChatGPT to be more cohesive and enhances how I typed my problems and common mistakes
## Initial Setup (Important)
<img width="952" height="738" alt="{32881EE6-0003-464B-9FEE-6EB1C9C3EE81}" src="https://github.com/user-attachments/assets/5a24a632-ded7-4457-b937-c1eca0cd31ce" />

Setting up the AD  
Connect the AD to the network using the following information:

- **IP Address:** 10.0.5.5  
- **Netmask:** 255.255.255.0  
- **Gateway:** 10.0.5.2  
- **DNS:** 10.0.5.2  

---

## Important Information to Know
- Login to the **admin account** when setting up.  
- During AD setup, assign the **roles to edit AD** through the setup wizard.  
- Sometimes the **preferred DNS server IP resets** — set it again or you won’t be able to ping other things in the domain.  
- Set up reverse DNS: Add a reverse primary lookup for all IP addresses in the `10.0.5.0/24` network by selecting **New Zone**. Use defaults, and add a **Network ID** of `10.0.5` (do **not** add `.2` at the end).  
- When making the domain, add it as a **forest** with `.local` as the suffix.  

---

## Important Commands
- Use **nslookup** to confirm DNS is working and connected properly.  

<img width="886" height="902" alt="image" src="https://github.com/user-attachments/assets/80292887-e9d4-4a35-8d50-100f1636e693" />  

*Make sure this is setup correctly or there will be problems.*  

---

## Common Mistakes
- Forgot to update **preferred DNS server**.  
- Logged in with the old `-loc` account instead of the **domain account**.  
- Didn’t make a separate **non-admin user** on the AD (needed for proper use).  
- Skipped setting up the **reverse lookup zone**, breaking name-to-IP resolution.  
- Typed the **gateway or netmask wrong** (even one digit off = no network).  
- Forgot to **restart the server** after AD/DNS setup (services don’t apply until reboot).  
- Added the domain incorrectly (left off `.local` or used a hostname instead).  
- Pointed DNS to the wrong server (e.g., Google DNS instead of AD DNS).  
- Didn’t allow enough **propagation time** after setup, assumed it was broken.  
- Misconfigured the **firewall** blocking DNS or AD ports.  

---

