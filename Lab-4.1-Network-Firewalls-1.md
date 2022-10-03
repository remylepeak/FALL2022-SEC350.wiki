## **Update VYOS:**

- More VYOs commands after mostly updating both firewalls FW01 and FW-MGMT

- Many important commands to update firewall rules

- RIP, firewall zones, etc

set firewall name DMZ-to-LAN rule 1 action accept

set firewall name DMZ-to-LAN default-action 'drop'

set firewall name DMZ-to-LAN enable-default-log

set zone-policy zone WAN from LAN firewall name LAN-to-WAN

set nat destination rule 10 description inbound-interface eth0



