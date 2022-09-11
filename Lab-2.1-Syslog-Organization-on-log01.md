## Additional VYOS commands:

- set system syslog host 172.16.50.5 facility authpriv level info


## SSH Authentication:

- Must configure a proper username and password along with working VM
- If you want to configure your own keys:

ssh-keygen

ssh-copy-id username@remote_host

cat ~/.ssh/id_rsa.pub | ssh username@remote_host "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"

mkdir -p ~/.ssh

echo public_key_string >> ~/.ssh/authorized_keys

ssh username@remote_host

- Process may already be configured and can just ssh username@remote_host alternatively

## Additional Rsyslog commands:

- nano /etc/rsyslog.conf
- cd /etc/rsyslog.d/
- cd /var/log/remote-syslog/
- wget https://url.com/...
- cat filename.conf
- ls -lR --color /var/log/remote-syslog
- cat /var/log/remote-syslog/web01-remy/2022.09.11.sshd.log
- nano /etc/rsyslog.d/SEC350.conf     authpriv.* @172.16.50.5

## Difficulties/Observations

I didn't have that many issues after the problem with my Vm was sorted. I am still unsure how that happened where invalid request messages were constantly being set that filled up all the storage. Still, everything was configured properly so I was able to complete the lab. 

