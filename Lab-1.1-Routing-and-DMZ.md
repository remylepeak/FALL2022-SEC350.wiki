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
