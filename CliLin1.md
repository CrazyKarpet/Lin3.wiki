## CentOS config
/etc/sysconfig/network-scripts/ifcfg-eth0
```
TYPE=Ethernet
PROXY_METHOD=none
BROWSER_ONLY=no
BOOTPROTO=static
DEFROUTE=yes
NAME=eth0
UUID=5dfb2e42-dde5-4a61-b703-456a5ec5779c
DEVICE=eth0
ONBOOT=yes
IPADDR=192.168.1.163
NETMASK=255.255.255.0
GATEWAY=192.168.1.1
DNS=192.168.1.1
```

timesyncd
Status of the service
```
sudo systemctl status systemd-timesyncd
```

Get infos
```
timedatectl
timedatectl show-timesync
sudo timedatectl set-timezone Zurich/Europe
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
