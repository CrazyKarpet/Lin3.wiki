# timesyncd
Status of the service
```
sudo systemctl status systemd-timesyncd
```

Get infos
```
timedatectl
```

Config file `/etc/systemd/timesyncd.conf`
```
[Time]
NTP=0.ch.pool.ntp.org
FallbackNTP=1.ch.pool.ntp.org 2.ch.pool.ntp.org 3.ch.pool.ntp.org
#RootDistanceMaxSec=5
#PollIntervalMinSec=32
#PollIntervalMaxSec=2048
#ConnectionRetrySec=30
#SaveIntervalSec=60
```

>Get all time zone
>https://www.ntppool.org/zone/ch

# Server
## NTP
Install ntp
```
sudo apt install ntp
```
Config file `/etc/ntpsec/ntp.conf`
```
server 0.ch.pool.ntp.org
server 1.ch.pool.ntp.org
server 2.ch.pool.ntp.org
server 3.ch.pool.ntp.org
```
Restart
```
sudo systemctl restart ntp
```
