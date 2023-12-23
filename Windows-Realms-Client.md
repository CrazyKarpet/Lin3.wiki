# Pre tests

## User can have a TGT Ticket

![image](https://github.com/CrazyKarpet/Lin3/assets/36300869/7f2eef29-b58f-4421-b8d4-524dc7dc8fb2)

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
runas /USER:louc@LIN3.LOCAL cmd
```
