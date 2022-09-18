## **Configuring Wazuh Client:**

- Single command to start installation 

curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a

- Must open up multiple ports if not done so already 

firewall-cmd --zone=public --permanent --add-port=1515/tcp

1515/tcp
1514/tcp
514/tcp
514/udp
55000/tcp
443/tcp

## **Addiontonal Wazuh commands:**

systemctl daemon-reload

systemctl enable wazuh-agent

systemctl start wazuh-agent

/var/ossec/etc

/var/ossec/etc/ossec.conf

## **Log02:**

- Remember Log02 will be moved from the DMZ to LAN

172.16.150.5

nano /etc/rsyslog.d/sec350.conf

systemctl restart rsyslog

 
- Change vyos Syslog configuration

