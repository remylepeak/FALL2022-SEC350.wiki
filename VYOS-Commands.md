## **Debian Linux VYOS (FW01):**

**configure, commit, save**

set system host-name fw1-remy

show interfaces

delete interfaces ethernet eth0 address dhcp

set interfaces ethernet eth0 description SEC350-WAN

set interfaces ethernet eth0 address 10.0.17.116/24

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2

set system login user [user] authentication platintext-password [password]

**Other VYOS commands**

set nat source rule 10 description "NAT FROM DMZ to WAN"

set nat source rule 10 outbound-interface eth0

set nat source rule 10 source address 172.16.50.0/29

set nat source rule 10 translation address masquerade

set service dns forwarding listen-address 172.16.50.2

set service dns forwarding allow-from 172.16.50.0/29

set service dns forwarding system
