
# Server
## NTP
Install ntpsec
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
