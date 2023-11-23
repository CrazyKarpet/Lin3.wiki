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
w32tm /config /syncfromflags:manual /manualpeerlist:"192.168.100.10 0.ch.pool.ntp.org 1.ch.pool.ntp.org 2.ch.pool.ntp.org"
```

Update config
```
w32tm /config /update
```

Check result
```
w32tm.exe /query /status /verbose
