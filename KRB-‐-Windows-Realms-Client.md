# Pre tests

## Install MIT Kerberos
http://web.mit.edu/kerberos/dist/kfw/4.0/kfw-4.0.1-amd64.msi

`C:\ProgramData\MIT\Kerberos5\krb5.ini`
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

kadmin.local
```
addprinc host/DESKTOP-21BCHQ6.lin3.local
```

## User can have a TGT Ticket

![image](https://github.com/CrazyKarpet/Lin3/assets/36300869/7f2eef29-b58f-4421-b8d4-524dc7dc8fb2)

## Get TGT with powershell
```
kinit username
```
> Klist ne fonctionne pas !

Lister le ticket
```
ls C:\temp\
type .\krb5cache
```

## Variable d'env
![image](https://github.com/CrazyKarpet/Lin3/assets/70370923/45f41e73-e917-463a-bde5-b6f0cbc7538d)


# Server Side Settings

/etc/krb5.conf 
```
[realms]
 LIN3.LOCAL = {
 ...
  supported_enctypes = aes256-cts-hmac-sha1-96:normal aes128-cts-hmac-sha1-96:normal
 ...
 }
```

# Client Side Settings
windows powershell
```powershell
ksetup /setrealm LIN3.LOCAL
ksetup /MapUser * *
ksetup /addkpasswd LIN3.LOCAL lin3.local
ksetup /SetComputerPassword Pa$$w0rd
ksetup /setdomain LIN3.LOCAL
ksetup /AddKdc LIN3.LOCAL
ksetup /addhosttorealmmap .lin3.local LIN3.LOCAL
```
Test from windows powershell
```powershell
runas /USER:centos9@LIN3.LOCAL cmd
```

## Kinit
```
C:\ProgramData\MIT\Kerberos5
```