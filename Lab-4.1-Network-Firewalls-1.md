## **Update VYOS:**

- More VYOs commands after mostly updating both firewalls FW01 and FW-MGMT

- Many important commands to update firewall rules

- RIP, firewall zones, etc

set firewall name DMZ-to-LAN rule 1 action accept

set firewall name DMZ-to-LAN default-action 'drop'

set firewall name DMZ-to-LAN enable-default-log

set zone-policy zone WAN from LAN firewall name LAN-to-WAN

set nat destination rule 10 description inbound-interface eth0


## **Reflection:**

Ran into quite a few issues with this lab, mostly due to misconfiguration of VYOS commands through the firewall. This prevented me from completing many goals until I put the correct VYOS commands. Had some continuing issues with the Wazuh server, so I chose to forgoe that part for now and try to fix it in the next labs. Most of the commands make sense to me in how they work, just have to practice them to get used to the order and such. 
