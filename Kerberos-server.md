
## Domain
```
Realm: crazy.local
Primary KDC: kdc01.crazy.local
Secondary KDC: kdc02.crazy.local
User principal: centos
Admin principal: centos/admin
```

## Install kerberos-kdc
```
yum -y install krb5-server krb5-libs
```

## Create the new realm
`cat /etc/krb5.conf`
```less
[logging]                                  
 default = FILE:/var/log/krb5libs.log      
 kdc = FILE:/var/log/krb5kdc.log           
 admin_server = FILE:/var/log/kadmind.log  
                                           
[libdefaults]                              
 ticket_lifetime = 24000                   
 default_realm = CRAZY.LOCAL             
                                           
[realms]                                   
 CRAZY.LOCAL = {                         
  kdc = KDC01.CRAZY.LOCAL:88           
  admin_server = KDC01.CRAZY.LOCAL:749 
  default_domain = CRAZY.LOCAL           
 }                                         
                                           
[domain_realm]                             
 .crazy.local = CRAZY.LOCAL            
 crazy.local = CRAZY.LOCAL             
                                           
[kdc]                                      
 profile = /var/kerberos/krb5kdc/kdc.conf  

[pam]
 debug = false
 ticket_lifetime = 36000
 renew_lifetime = 36000
 forwardable = true
 krb4_convert = false
```
