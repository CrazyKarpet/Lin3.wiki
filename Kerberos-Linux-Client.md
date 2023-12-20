## Sources 
https://www2.microstrategy.com/producthelp/Current/InstallConfig/en-us/Content/installing_kerberos_authentication_service.htm  
https://www.thegeekdiary.com/how-to-install-and-configure-kerberos-in-centos-rhel-7/  


https://linuxconfig.org/how-to-install-kerberos-kdc-server-and-client-on-ubuntu-18-04  
https://www.easyredmine.com/documentation-of-easy-redmine/article/how-to-set-up-kerberos-authentication  



## Config

`sudo apt install libpam-krb5 libpam-ccreds`

/etc/hosts
```
192.168.1.165   lin-louc-ks-01 lin-louc-ks-01.lin3.local lin3.local LIN3.LOCAL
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
  kdc = lin-louc-ks-01.lin3.local
  admin_server = lin-louc-ks-01.lin3.local
 }

[domain_realm]
  .lin3.local = LIN3.LOCAL
  lin3.local = LIN3.LOCAL
```

