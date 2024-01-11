## SSH
```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server
Set-Service sshd -StartupType Automatic
Set-Service ssh-agent -StartupType Automatic
Start-Service sshd
Start-Service ssh-agent

New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

Changer le fuseau horaire
```
Get-TimeZone
Set-TimeZone -Name "W. Europe Standard Time" -Passthru
```
## NTP
```powershell
w32tm /config /syncfromflags:manual /manualpeerlist:"192.168.1.162 0.ch.pool.ntp.org 1.ch.pool.ntp.org 2.ch.pool.ntp.org"
```

Update config
```
w32tm /config /update
w32tm /resync /nowait
w32tm /resync
w32tm /resync /rediscover
net stop w32time
net start w32time
```

Check result
```
w32tm /query /status /verbose
w32tm /query /peers
w32tm /peers
w32tm /source
```
```
C:\Users\Administrateur>w32tm.exe /query /status /verbose
Indicateur de dérive : 0(Aucun avertissement)
Couche : 3 (Référence secondaire, synchronisée par (S)NTP)
Précision : -23 (119.209ns par battement)
Délai de racine : 0.0277857s
Dispersion de racine : 7.7946618s
ID de référence : 0x0A0A0A83 (IP de la source :  10.10.10.131)
Heure de la dernière synchronisation réussie : 23.11.2023 11:38:15
Source : 10.10.10.131
Intervalle d’interrogation : 10 (1024s)

Décalage de phase : -0.0038912s
Fréquence d’horloge : 0.0156250s
Ordinateur d’état : 2 (Synchroniser)
Indicateur de source de temps : 0 (Aucun)
Rôle de serveur : 0 (Aucun)
Erreur lors de la dernière synchronisation : 0 (La commande s’est terminée correctement.)
Durée écoulée depuis l’heure de la dernière synchronisation réussie : 42.9457789s
```