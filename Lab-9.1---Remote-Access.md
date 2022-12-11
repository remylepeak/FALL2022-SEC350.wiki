## **Install Wireguard:**

[WireGuard](https://www.wireguard.com/install/)

- The first step is to install the Windows Wireguard client on traveler
- This creates the wireguard tunnel, which will be called mgmt-vpn
- Follow the setup to create a tunnel, the final product is shown below with everything configured
- This cannot be completed until a new interface is added on edge01

![image](https://user-images.githubusercontent.com/60207108/206928734-a2c3d5ab-e68e-441a-8429-73a5bc9e66d7.png)

- run the following commands to update the edge firewall


run generate pki wireguard key-pair install interface wg0

set interfaces wireguard wg0 address 10.0.99.1/24

set interfaces wireguard wg0 peer traveler-remy allowed-ips 10.0.99.100/32

set interfaces wireguard wg0 peer traveler-remy public-key "PEER-PUBKEY"

set interfaces wireguard wg0 port 51820


![image](https://user-images.githubusercontent.com/60207108/206888894-e180a04e-993e-4b16-85b3-f0583fc221db.png)

- **Use putty to copy the keys back and forth without typing **

***


## **Additional Firewall Commands:**


### VPN-to-LAN

- set firewall name VPN-to-LAN default-action drop
- set firewall name VPN-to-LAN enable-default-log
- set firewall name VPN-to-LAN rule 10 action accept
- set firewall name VPN-to-LAN rule 10 destination address 172.16.200.11
- set firewall name VPN-to-LAN rule 10 destination port 3389
- set firewall name VPN-to-LAN rule 10 protocol tcp
- set firewall name VPN-to-LAN rule 10 source address 10.0.99.100

### LAN-to-VPN

- set firewall name LAN-to-VPN default-action drop
- set firewall name LAN-to-VPN enable-default-log
- set firewall name LAN-to-VPN rule 1 action accept
- set firewall name LAN-to-VPN rule 1 state established enable

### VPN Zone

- set zone-policy zone LAN from VPN firewall name VPN-to-LAN
- set zone-policy zone VPN from LAN firewall name LAN-to-VPN
- set zone-policy zone VPN interface wg0

### FW-MGMT Firewall LAN-to-MGMT

- set firewall name LAN-to-MGMT rule 30 action accept
- set firewall name LAN-to-MGMT rule 30 destination address 172.16.200.11
- set firewall name LAN-to-MGMT rule 30 destination port 3389
- set firewall name LAN-to-MGMT rule 30 protocol TCP 
- set firewall name LAN-to-MGMT rule 30 source address 10.0.99.100


***


## **RDP: **

- enable RDP by using Server Manager
- In Remote desktop settings under Local Settings, click disabled. Unless it is already enabled
- In system properties, go to Remote section Desktop section and find Allow remote connections
- Once this is applied and refreshed, RDP should work

![image](https://user-images.githubusercontent.com/60207108/206930360-6799c189-8d1c-4807-80c6-03fb98c5db58.png)

***
