## **FW01 Firewall Commands:**

- set nat source rule
- 
- 
- 
- 
- 
- 
- 
- 
- 
- 
- 

## **FW-MGMT Firewall Commands:**

- set interfaces ethernet eh0 description SEC350-LAN
- set interfaces ethernet eh1 description SEC350-MGMT
- set system host-name fw-mgmt-remy
- set interfaces ethernet eth0 address 172.16.150.3/24
- set interfaces ethernet eth1 address 172.16.200.2/28
- set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
- set service dns forwarding listen-address 172.16.150.2
- set service dns allow-from 172.16.150.0/24
- set service dns forwarding system
- set protocols rip network rip interface eth0
- set protocols rip network '172.16.200.0/28'
- **commit, save**