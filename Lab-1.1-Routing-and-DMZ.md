# Make sure to actually turn the FW01 firewall on before trying to configure firewall settings....

## **Ubuntu Linux Setup commands (RW01):**

sudo adduser remy

passwd

sudo usermod -aG sudo remy

sudo hostnamectl set-hostname remy

su - remy

nmtui (for network connection)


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
