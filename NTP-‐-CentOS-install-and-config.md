```bash
sudo dhclient
sudo dhclient -r

yum install nano

ip a

nano /etc/sysconfig/network-scripts/ifcfg-eth0

DEVICE=eth0
ONBOOT=yes
IPADDR=192.168.1.163
NETMASK=255.255.255.0
GATEWAY=192.168.1.1
DNS=192.168.1.1

yum -y install openssh-server openssh-clients
yum install ntp

nano /etc/ntp.conf 

_add  server 192.168.1.162_

systemctl start ntpd
systemctl enable ntpd
```
Set a new hostname
```
hostnamectl set-hostname KDC01.crazy.local
```