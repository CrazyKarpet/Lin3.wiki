## Sources 

https://linuxconfig.org/how-to-install-kerberos-kdc-server-and-client-on-ubuntu-18-04  
https://www.easyredmine.com/documentation-of-easy-redmine/article/how-to-set-up-kerberos-authentication  



## Config

`sudo apt install libpam-krb5 libpam-ccreds krb5-user`

/etc/hosts
```
10.0.4.11   lin-centos9-ks-01 lin-centos9-ks-01.lin3.local lin3.local LIN3.LOCAL
```

/etc/krb5.conf
```
[libdefaults]
 ticket_lifetime = 24h
 renew_lifetime = 7d
 forwardable = true
 rdns = false
 default_realm = LIN3.LOCAL
 dns_lookup_realm = true
 dns_lookup_kdc = true
 dns_fallback = yes

[realms]
 LIN3.LOCAL = {
  kdc = lin-centos9-ks-01.lin3.local
  admin_server = lin-centos9-ks-01.lin3.local
 }

[domain_realm]
  .lin3.local = LIN3.LOCAL
  lin3.local = LIN3.LOCAL
```

