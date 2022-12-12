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

### Firewall configuration

- firewall commands that will be added to LAN-to-MGMT
- this will join WKS01 to the domain
![image](https://user-images.githubusercontent.com/60207108/206958813-1cbb93c4-9539-48ea-b959-29b9246b4df5.png)

- this will allow CA management from mgmt01 
![image](https://user-images.githubusercontent.com/60207108/206959941-282a725a-a4d1-4487-8ec5-d2ae307624fc.png)

- this will allow 443 connection (TCP) on the LAN-to-DMZ firewall
![image](https://user-images.githubusercontent.com/60207108/206960626-85ede6fa-9c6e-4af0-86cc-08ee8cd54222.png)


### Wks01

- this needs to be joined to the domain

- once the firewall rule is added, go to Wks01 and point to the new DNS
- go to the control panel, navigate to the system settings and change the domain to remy.local


## **CA:**

- configure the CA VM Cent0s
- has an IP address of 172.16.200.12/28, called ca-remy
- add a sudo user and the DNS after changing the root password
- will add more firewall rules shortly


## **Linux CA:**

- this certificate should have the following
- COUNTRY    "US"
- PROVINCE   "Vermont"
- CITY       "Burlington"
- ORG        "Champlain College"
- EMAIL      "admin@sec350.net"
- OU         "SEC350"

- these commands will install rsa

sudo yum install epel-release

sudo yum install easy-rsa

## **NGINX:**

- this command will create the key on nginx

openssl req -new -newkey rsa:2048 -nodes -keyout [SERVERNAME].key -out [SERVERNAME].csr

- transfer the csr to nginx and sign the certificate

cd ~/easy-rsa

./easyrsa import-req /tmp/[FILENAME].req [SERVERNAME]

- will have a successful output

./easyrsa sign-req server [SERVERNAME]

- the filepath needs to be specified for the file output

/home/[NAMEDSUDOUSER]/easy-rsa/pki/issued/[SERVERNAME].crt

