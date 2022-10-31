set system host-name fw1-remy

show interfaces

delete interfaces ethernet eth0 address dhcp

set interfaces ethernet eth0 description SEC350-WAN

set interfaces ethernet eth0 address 10.0.17.116/24

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2

set system login user [user] authentication platintext-password [password]

set nat source rule 10 description "NAT FROM DMZ to WAN"

set nat source rule 10 outbound-interface eth0

set nat source rule 10 source address 172.16.50.0/29

set nat source rule 10 translation address masquerade

set service dns forwarding listen-address 172.16.50.2

set service dns forwarding allow-from 172.16.50.0/29

set service dns forwarding system

set nat source rule 11 description "NAT FROM LAN TO WAN"

set nat source rule 11 outbound-interface eth0

set nat source rule 11 source address 172.16.150.0/24

set nat source rule translation address masquerade

set service dns forwarding listen-address 172.16.200.10

set service dns forwarding allow-from 172.16.200.0/28

set system syslog host 172.16.200.10 facility authpriv level into

set protocols rip interface eth2

set nat soruce rule 20 description "NAT FROM MGMT TO WAN"

set nat source rule 20 outbound-interface eth0

set nat source rule 20 source address 172.16.200.0/28

set nat source rule 20 translation address masquerade
