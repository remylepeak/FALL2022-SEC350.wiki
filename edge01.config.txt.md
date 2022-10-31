set system host-name fw1-remy

delete interfaces ethernet eth0 address dhcp

set interfaces ethernet eth0 description SEC350-WAN

set interfaces ethernet eth1 description SEC350-DMZ

set interfaces ethernet eth2 description SEC350-LAN

set interfaces ethernet eth0 address 10.0.17.116/24

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2

set system login user [user] authentication platintext-password [password]

set firewall name DMZ-to-LAN

set firewall name DMZ-to-LAN default-action 'drop'

set firewall name DMZ-to-LAN enable-default-log

set firewall name DMZ-to-LAN rule 1 action 'accept'

set firewall name DMZ-to-LAN rule 1 state established 'enable'

set firewall name DMZ-to-LAN rule 10 action 'accept'

set firewall name DMZ-to-LAN rule 10 destination address '172.16.200.10'

set firewall name DMZ-to-LAN rule 10 destination port '1514'

set firewall name DMZ-to-LAN rule 10 protocol 'udp'

set firewall name DMZ-to-WAN default-action 'drop'

set firewall name DMZ-to-WAN enable-default-log

set firewall name DMZ-to-WAN rule 1 action 'accept'

set firewall name DMZ-to-WAN rule 1 state established 'enable'

set firewall name DMZ-to-WAN rule 10 action 'accept'

set firewall name DMZ-to-WAN rule 10 description 'allow web01 to update network time'

set firewall name DMZ-to-WAN rule 10 destination port '123'

set firewall name DMZ-to-WAN rule 10 protocol 'udp'

set firewall name DMZ-to-WAN rule 10 source address '172.16.50.3'

set firewall name LAN-to-DMZ default-action 'drop'

set firewall name LAN-to-DMZ enable-default-log

set firewall name LAN-to-DMZ rule 1 action 'accept'

set firewall name LAN-to-DMZ rule 1 state established 'enable'

set firewall name LAN-to-DMZ rule 10 action 'accept'

set firewall name LAN-to-DMZ rule 10 description 'Allow LAN access to Web01 HTTP'

set firewall name LAN-to-DMZ rule 10 destination address '172.16.50.5'

set firewall name LAN-to-DMZ rule 10 destination port '80'

set firewall name LAN-to-DMZ rule 10 protocol 'tcp'

set firewall name LAN-to-DMZ rule 20 action 'accept'

set firewall name LAN-to-DMZ rule 20 destination address '172.16.50.1-172.16.50.6'

set firewall name LAN-to-DMZ rule 20 destination port '22'

set firewall name LAN-to-DMZ rule 20 protocol 'tcp'

set firewall name LAN-to-DMZ rule 20 source address '172.16.200.11'

set firewall name LAN-to-WAN default-action 'drop'

set firewall name LAN-to-WAN enable-default-log

set firewall name LAN-to-WAN rule 1 action 'accept'

set firewall name WAN-to-DMZ default-action 'drop'

set firewall name WAN-to-DMZ enable-default-log

set firewall name WAN-to-DMZ rule 10 action 'accept'

set firewall name WAN-to-DMZ rule 10 description 'Allow WAN Access to Web01 HTTP'

set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.5'

set firewall name WAN-to-DMZ rule 10 destination port '80'

set firewall name WAN-to-DMZ rule 10 protocol 'tcp'

set firewall name WAN-to-DMZ rule 20 action 'accept'

set firewall name WAN-to-DMZ rule 20 state established 'enable'

set firewall name WAN-to-DMZ rule 30 action 'accept'

set firewall name WAN-to-DMZ rule 30 description 'Allow WAN to ssh to jump'

set firewall name WAN-to-DMZ rule 30 destination address '172.16.50.4'

set firewall name WAN-to-DMZ rule 30 destination port '22'

set firewall name WAN-to-DMZ rule 30 protocol 'tcp'

set firewall name WAN-to-LAN default-action 'drop'

set firewall name WAN-to-LAN enable-default-log

set firewall name WAN-to-LAN rule 1 action 'accept'

set firewall name WAN-to-LAN rule 1 state established 'enable'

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

set zone-policy zone DMZ from LAN firewall name 'LAN-to-DMZ'

set zone-policy zone DMZ from WAN firewall name 'WAN-to-DMZ'

set zone-policy zone DMZ interface 'eth1'

set zone-policy zone LAN from DMZ firewall name 'DMZ-to-LAN'

set zone-policy zone LAN from WAN firewall name 'WAN-to-LAN'

set zone-policy zone LAN interface 'eth2'

set zone-policy zone WAN from DMZ firewall name 'DMZ-to-WAN'

set zone-policy zone WAN from LAN firewall name 'LAN-to-WAN'

set zone-policy zone WAN interface 'eth0'

set service ssh listen-address '172.16.150.2'

set service ssh loglevel 'verbose'

set service dns forwarding allow-from '172.16.50.0/29'

set service dns forwarding allow-from '172.16.150.0/24'

set service dns forwarding listen-address '172.16.50.2'

set service dns forwarding listen-address '172.16.150.2'

set service dns forwarding system

