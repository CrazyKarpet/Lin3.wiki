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
[ec2-user@centos9-ks-01 ~]$ chronyc tracking
Reference ID    : 0A00040A (10.0.4.10)
Stratum         : 3
Ref time (UTC)  : Thu Jan 11 10:58:35 2024
System time     : 0.000081988 seconds fast of NTP time
Last offset     : +0.000112982 seconds
RMS offset      : 0.000112982 seconds
Frequency       : 3.271 ppm slow
Residual freq   : +1.672 ppm
Skew            : 0.388 ppm
Root delay      : 0.002254333 seconds
Root dispersion : 0.943991840 seconds
Update interval : 64.8 seconds
Leap status     : Normal

```


```
systemctl start chronyd
systemctl enable chronyd
```
## Timesyncd


Update region
```
timedatectl
timedatectl list-timezones
timedatectl set-timezone Europe/Zurich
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
