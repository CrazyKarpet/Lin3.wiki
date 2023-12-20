## Sources
https://www2.microstrategy.com/producthelp/Current/InstallConfig/en-us/Content/installing_kerberos_authentication_service.htm  
https://www.thegeekdiary.com/how-to-install-and-configure-kerberos-in-centos-rhel-7/  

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
  kdc = kdc01.crazy.local:88           
  admin_server = kdc01.crazy.local:749 
  default_domain = crazy.local           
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
`/var/kerberos/krb5kdc/kdc.conf`
```less
[kdcdefaults]                                                                   
 kdc_ports = 88                                                                 
 acl_file = /var/kerberos/krb5kdc/kadm5.acl                                     
 dict_file = /usr/dict/words                                                    
 admin_keytab = /var/kerberos/krb5kdc/kadm5.keytab                              
                                                                                
[realms]                                                                        
 CRAZY.LOCAL = {                                                              
  master_key_type = des-cbc-crc                                                 
  database_name = /var/kerberos/krb5kdc/principal                               
  admin_keytab = /var/kerberos/krb5kdc/kadm5.keytab                             
  supported_enctypes = des-cbc-crc:normal des3-cbc-raw:normal des3-cbc-sha1:normal des-cbc-crc:v4 des-cbc-crc:afs3                                              
  kadmind_port = 749                                                            
  acl_file = /var/kerberos/krb5kdc/kadm5.acl                                    
  dict_file = /usr/dict/words                                                   
 }
```
## ACL
`/var/kerberos/krb5kdc/kadm5.acl`
```less
*/admin@CRAZY.LOCAL *
```
## Create Database
```
kdb5_util create -s
```
```
Loading random data
Initializing database '/var/kerberos/krb5kdc/principal' for realm 'CRAZY.LOCAL',
master key name 'K/M@CRAZY.LOCAL'
You will be prompted for the database Master Password.
It is important that you NOT FORGET this password.
Enter KDC database master key: 
Re-enter KDC database master key to verify:
```
With password : `Pa$$w0rd`

## Start service
```
systemctl start krb5kdc.service
systemctl status krb5kdc.service
```