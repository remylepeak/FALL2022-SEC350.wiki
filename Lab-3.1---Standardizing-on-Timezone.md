## **System Logs:**

- Follow lab steps to provide detailed timestamps of individual VM's
- Also sync up Vm's so that they all read the same time
- Command to provide detailed timestamp by commenting out high precision timestamps
- **The command to comment slightly differs in different OS, like Ubuntu vs Centos**

sudo nano /etc/rsyslog.conf

- Command to show logs are working and receiving entries

logger -t test whattimeisit

sudo cat /var/log/syslog | grep whatimeisit

-