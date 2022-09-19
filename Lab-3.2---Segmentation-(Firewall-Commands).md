## **FW01 Firewall Commands:**

- set nat source rule 10 description "NAT FROM DMZ TO WAN"
- set nat source rule 10 outbound-interface eth0
- set nat source rule 10 source address 172.16.50.0/29
- set nat source rule 10 translation address masquerade
- set service dns forwarding listen-address 172.16.50.2
- set service dns forwarding allow-from 172.16.50.0/29
- set service dns forwarding
- set system name-server 10.0.17.2
- set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
- set nat source rule 11 description "NAT FROM LAN TO WAN"
- set nat source rule 11 outbound-interface eth0
- set nat source rule 11 source address 172.16.150.0/24
- set nat source rule translation address masquerade 
- set service dns forwarding listen-address 172.16.200.10
- set service dns forwarding allow-from 172.16.200.0/28
- set system syslog host 172.16.200.10 facility authpriv level into
- set protocols rip interface eth2
- set nat soruce rule 20 description "NAT FROM MGMT TO WAN"
- set nat source rule 20 outbound-interface eth0
- set nat source rule 20 source address 172.16.200.0/28
- set nat source rule 20 translation address masquerade
- **commit, save**
- delete system syslog host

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