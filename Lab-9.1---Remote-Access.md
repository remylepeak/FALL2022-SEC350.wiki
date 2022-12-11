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

- Use putty to copy the keys back and forth without typing 

***


## **Additional Firewall Commands:**


### VPN-to-LAN

### LAN-to-VPN

### VPN Zone

### FW-MGMT Firewall LAN-to-MGMT
