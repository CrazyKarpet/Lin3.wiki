## Sources
https://www2.microstrategy.com/producthelp/Current/InstallConfig/en-us/Content/installing_kerberos_authentication_service.htm  
https://www.thegeekdiary.com/how-to-install-and-configure-kerberos-in-centos-rhel-7/  

## Domain
```
Realm: lin3.local
```

## Install kerberos-kdc
```
yum -y install krb5-server krb5-libs krb5-workstation
```

## Create the new realm
`cat /etc/krb5.conf`
```less
# To opt out of the system crypto-policies configuration of krb5, remove the
# symlink at /etc/krb5.conf.d/crypto-policies which will not be recreated.
includedir /etc/krb5.conf.d/

[logging]
 default = FILE:/var/log/krb5libs.log
 kdc = FILE:/var/log/krb5kdc.log
 admin_server = FILE:/var/log/kadmind.log

[libdefaults]
 dns_lookup_realm = false
 ticket_lifetime = 24h
 renew_lifetime = 7d
 forwardable = true
 rdns = false
 pkinit_anchors = FILE:/etc/pki/tls/certs/ca-bundle.crt
 default_realm = LIN3.LOCAL
 default_ccache_name = KEYRING:persistent:%{uid}

[realms]
 LIN3.LOCAL = {
  supported_enctypes = aes256-cts-hmac-sha1-96:normal aes128-cts-hmac-sha1-96:normal
  kdc = centos9-ks-01.lin3.local
  admin_server = centos9-ks-01.lin3.local
 }

[domain_realm]
  .lin3.local = LIN3.LOCAL
  lin3.local = LIN3.LOCAL
```
`/var/kerberos/krb5kdc/kdc.conf`
```less
[kdcdefaults]
    kdc_ports = 88
    kdc_tcp_ports = 88
    spake_preauth_kdc_challenge = edwards25519

[realms]
 LIN3.LOCAL = {
  #master_key_type = aes256-cts
  acl_file = /var/kerberos/krb5kdc/kadm5.acl
  dict_file = /usr/share/dict/words
  admin_keytab = /var/kerberos/krb5kdc/kadm5.keytab
  supported_enctypes = aes256-cts:normal aes128-cts:normal des3-hmac-sha1:normal arcfour-hmac:normal camellia256-cts:normal camellia128-cts:normal des-hmac-sha1:normal des-cbc-md5:normal des-cbc-crc:normal
 }
```
## ACL
`/var/kerberos/krb5kdc/kadm5.acl`
```less
*/admin@LIN3.LOCAL      *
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
systemctl enable krb5kdc.service
systemctl status krb5kdc.service


systemctl start kadmin.service
systemctl enable kadmin.service
systemctl status kadmin.service

```