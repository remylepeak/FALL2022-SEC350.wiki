# Make sure all the VM's you need are turned on before trying to configure firewall settings....

## **Ubuntu Linux Setup commands (RW01):**

sudo adduser remy

passwd

sudo usermod -aG sudo remy

sudo hostnamectl set-hostname remy

su - remy

nmtui (for network connection)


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


## **Configuring Centos (WEB01):**

nmtui (for basic network connections and hostname)

sudo adduser remy

sudo passwd remy

sudo usermod -aG wheel remy

su - remy

hostnamectl set-hostname web01-remy


## **Configuring SYSLOG Commands:**

yum -y install rsyslog

Systemctl start rsyslog

Systemctl stop rsyslog

Systemctl restart rsyslog


Sudo nano /etc/rsyslog.conf, then make sure to uncomment the 4 # in total

#Provides UDP syslog reception

#$ModLoad imudp

#$UDPServerRun 514

#Provides TCP syslog reception

#$ModLoad imtcp

#$InputTCPServerRun 514


The command to check to see if rsyslog is listening

netstat -tupan | grep '514'


If you want to tail a message, use logger -t test 'YOURMESSAGEHERE'
