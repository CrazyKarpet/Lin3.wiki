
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
sudo apt install krb5-kdc krb5-admin-server
```

## Create the new realm
```
sudo krb5_newrealm
```
