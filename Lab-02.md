# Lab 02

## initial setup thats important
<img width="952" height="738" alt="{32881EE6-0003-464B-9FEE-6EB1C9C3EE81}" src="https://github.com/user-attachments/assets/5a24a632-ded7-4457-b937-c1eca0cd31ce" />

Setting up the AD
Connect the AD to the network using the following information

IP Address: 10.0.5.5

Netmask: 255.255.255.0

Gateway 10.0.5.2

DNS 10.0.5.2

## Important Information to Know:
* Make sure to login to admin account when setting up.
* When setting up AD make sure to give the roles to edit AD through the setup wizard.
* Sometimes the preferred DNS server ip resets and you need to set it again or else you wont be able to ping other things in the domain through the domain account.
* Set up reverse dns doing this: Add a reverse primary lookup for all IP addresses in the 10.0.5.0/24 Network by selecting the New Zone options from the right-click context menu as shown below.  Use the defaults, and add a Network ID for 10.0.5. < do not try to add the 2 on the end because it doesnt need it
* When making the domain add it as a forest with .local as the .

## Important commands when setting up
* Make sure to use nslookup to see if it is connected properly

<img width="886" height="902" alt="image" src="https://github.com/user-attachments/assets/80292887-e9d4-4a35-8d50-100f1636e693" />

^Make sure this is setup correctly or there will be problems

## Mistakes
* Forgot to update preferred DNS server
* Forgot to login to account on the domain and was still on the -loc account setup in previous lab. 
* Didn't make a separate user on the ad that isnt the admin which was needed to properly use it.
