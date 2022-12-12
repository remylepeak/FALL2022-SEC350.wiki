## **AD/DNS:**

### Configuring mgmt02

- this will be done in server manager
- Install roles and features, then on the next page select 'Active Directory Domain Services'
- Complete the installation process, then promote this server to a domain controller
- Next add a forest, named remy.local
- make sure to remember the DSRM password

### Configuring Records

- We will configure forward and reverse DNS records for all Vms except traveler and wks01
- Navigate to previous github entries to find steps on how to do this
- In general add  new host (AAA) and then reverse lookup zones (PTR)
- specify the firewalls for each address as well

### Wks01

- this needs to be joined to the domain
- firewall commands that will be added to LAN-to-MGMT
![image](https://user-images.githubusercontent.com/60207108/206958813-1cbb93c4-9539-48ea-b959-29b9246b4df5.png)

- once this rule is added, go to Wks01 and point to the new DNS
- go to the control panel, navigate to the system settings and change the domain to remy.local


## **CA:**


### Rocky Linux


### Firewall configuration


## **Linux CA:**


## **NGINX:**


## **Wks01:**