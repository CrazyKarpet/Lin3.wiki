## CentOS config
```
sudo dhclient
sudo dhclient -r

yum install nano
ip a
```
/etc/sysconfig/network-scripts/ifcfg-eth0
```
DEVICE=eth0
ONBOOT=yes
IPADDR=192.168.1.163
NETMASK=255.255.255.0
GATEWAY=192.168.1.1
DNS=192.168.1.1

yum -y install openssh-server openssh-clients
yum install ntp
```
## Chrony
/etc/chrony.conf
``` 
server 192.168.1.162 iburst prefer
```
### Chrony debug
$ chronyc sources
```
MS Name/IP address         Stratum Poll Reach LastRx Last sample               
===============================================================================
^* 192.168.1.13 62               4   6    17    22    +28us[  +26us] +/-   27ms
```

```
systemctl start chronyd
systemctl enable chronyd
```
## Timesyncd

Status of the service
```
sudo systemctl status systemd-timesyncd
```

Get infos
```
timedatectl
timedatectl list-timezones
timedatectl set-timezone Europe/Zurich
```

Config file `/etc/systemd/timesyncd.conf`
```
[Time]
NTP=192.168.100.10
FallbackNTP=192.168.100.20
#RootDistanceMaxSec=5
#PollIntervalMinSec=32
#PollIntervalMaxSec=2048
#ConnectionRetrySec=30
#SaveIntervalSec=60
```

>Get all time zone
>https://www.ntppool.org/zone/ch

## Check result
```
cpnv@debian:~$ sudo tcpdump dst port 123
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on ens33, link-type EN10MB (Ethernet), snapshot length 262144 bytes
10:34:27.459987 IP 192.168.100.134.51735 > 192.168.100.10.ntp: NTPv4, Client, length 48
```
