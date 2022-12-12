## Overview:

This Lab will detail the first option of the chosen 3, where the goal will be to extract firewall messages and send them to be viewed by a Syslog listener on Wazuh. The firewall drop messages from /var/log/messages. 

We will have to configure the rsyslog file on DHCP01 as well as on the firewall(edge01). No firewall rules should need to be updated here, just rsyslog rules and file paths.

## Integration:

### DHCP01

This will be the Wazuh client for this configuration
The VM chosen must also have Ryslog enabled and running as well
This comes installed already
Must uncomment two specific lines so that rsyslog can receive the log files
First, navigate to rsyslog with 

	Sudo nano /etc/rsyslog.conf

Under this file location find the two specific lines in order to achieve your goal
Your file should look similar to the one below

You will also have to identify where the logs will be stored
This can be done by adding two lines at the bottom of the same file, rsyslog.conf

$template remote-incoming-logs, "/var/log/remote/edge01-parker.log"
*.* ?remote-incoming-logs

Restart rsyslog to save the changes to rsyslog 
If configured correctly, one should not have to update any firewall rules
Still, we will have to update edge01

### Edge01

Similarly to DHCP01, the rsyslog.conf file must be updated 
Add the following line to the bottom of the file
This must reflect the changes you made on DHCP01

	*.* @172.16.150.5:514


The same as on DHCP01, restart Rsyslog
The last step, once all the files are updated, add a section to the ossec.conf
This is located in the following
	
	/var/ossec/etc/ossec.conf

Make sure to update the file_name.log to your name
In my case it is edge01-remy.log
You should be able to view the firewall messages in Wazuh now



## Comments/References:

The following article was shared with me to help troubleshoot my issue of not receiving the logs initially, as I did not comment out those original lines
https://documentation.wazuh.com/current/cloud-service/your-environment/send-syslog-data.html#rsyslog-on-linux

This was a good refresher as well to use with rsyslog
https://documentation.wazuh.com/current/user-manual/manager/manual-syslog-output.html

