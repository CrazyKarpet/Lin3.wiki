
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
```
sudo krb5_newrealm
```
