
# Server
## NTP
Install ntpsec
```
sudo apt install ntp
```
Config file `/etc/ntpsec/ntp.conf`
```# /etc/ntpsec/ntp.conf, configuration for ntpd; see ntp.conf(5) for help

driftfile /var/lib/ntpsec/ntp.drift
leapfile /usr/share/zoneinfo/leap-seconds.list

# To enable Network Time Security support as a server, obtain a certificate
# (e.g. with Let's Encrypt), configure the paths below, and uncomment:
# nts cert CERT_FILE
# nts key KEY_FILE
# nts enable

# You must create /var/log/ntpsec (owned by ntpsec:ntpsec) to enable logging.
#statsdir /var/log/ntpsec/
#statistics loopstats peerstats clockstats
#filegen loopstats file loopstats type day enable
#filegen peerstats file peerstats type day enable
#filegen clockstats file clockstats type day enable

# This should be maxclock 7, but the pool entries count towards maxclock.
tos maxclock 11

# Comment this out if you have a refclock and want it to be able to discipline
# the clock by itself (e.g. if the system is not connected to the network).
tos minclock 4 minsane 3

# Specify one or more NTP servers.

# Public NTP servers supporting Network Time Security:
# server time.cloudflare.com nts

# pool.ntp.org maps to about 1000 low-stratum NTP servers.  Your server will
# pick a different set every time it starts up.  Please consider joining the
# pool: <https://www.pool.ntp.org/join.html
server 0.ch.pool.ntp.org
server 1.ch.pool.ntp.org
server 2.ch.pool.ntp.org
server 3.ch.pool.ntp.org

# Access control configuration; see /usr/share/doc/ntpsec-doc/html/accopt.html
# for details.
#
# Note that "restrict" applies to both servers and clients, so a configuration
# that might be intended to block requests from certain clients could also end
# up blocking replies from your own upstream servers.

# By default, exchange time with everybody, but don't allow configuration.
restrict default kod nomodify nopeer noquery limited

# Local users may interrogate the ntp server more closely.
restrict 127.0.0.1
restrict ::1
restrict 192.168.1.0 mask 255.255.255.0
```
Restart
```
sudo systemctl restart ntp
```

Check if Working

```
david@debian:~$ sudo systemctl status ntp
● ntpsec.service - Network Time Service
     Loaded: loaded (/lib/systemd/system/ntpsec.service; enabled; preset: enabled)
     Active: active (running) since Thu 2023-11-23 11:42:39 CET; 53s ago
       Docs: man:ntpd(8)
    Process: 524 ExecStart=/usr/libexec/ntpsec/ntp-systemd-wrapper (code=exited, status=0/SUC>
   Main PID: 542 (ntpd)
      Tasks: 1 (limit: 2265)
     Memory: 12.3M
        CPU: 68ms
     CGroup: /system.slice/ntpsec.service
             └─542 /usr/sbin/ntpd -p /run/ntpd.pid -c /etc/ntpsec/ntp.conf -g -N -u ntpsec:nt>

Nov 23 11:42:42 debian ntpd[542]: IO: Listen normally on 5 ens33 10.10.10.131:123
Nov 23 11:42:42 debian ntpd[542]: IO: Listen normally on 6 ens33 [fe80::20c:29ff:fe17:a52e%2]>
Nov 23 11:42:42 debian ntpd[542]: IO: new interface(s) found: waking up resolver
Nov 23 11:42:42 debian ntpd[542]: DNS: dns_probe: 0.ch.pool.ntp.org, cast_flags:8, flags:1
Nov 23 11:42:42 debian ntpd[542]: DNS: dns_check: processing 0.ch.pool.ntp.org, 8, 1
Nov 23 11:42:42 debian ntpd[542]: DNS: Pool skipping: 81.94.123.17
Nov 23 11:42:42 debian ntpd[542]: DNS: Pool skipping: 109.233.182.116
Nov 23 11:42:42 debian ntpd[542]: DNS: Pool skipping: 82.197.188.130
Nov 23 11:42:42 debian ntpd[542]: DNS: Pool skipping: 217.147.208.1
Nov 23 11:42:42 debian ntpd[542]: DNS: dns_take_status: 0.ch.pool.ntp.org=>good, 8
```
