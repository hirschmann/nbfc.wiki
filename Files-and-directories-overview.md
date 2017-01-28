## Windows
Install directory: `C:\Program Files (x86)\NoteBook FanControl\`  
Configs directory: `C:\Program Files (x86)\NoteBook FanControl\Configs\`  
Service settings: `C:\ProgramData\NbfcService\`  
GUI client settings: `%userprofile%\AppData\Roaming\StagWare\`

Get the NBFC service log of the last 7 days:

```powershell
Get-EventLog -LogName "Application" -Source "NoteBookFanControlService" -After $(Get-Date).AddDays(-7)`
```

## Linux
Install directory: `/opt/nbfc/`  
Configs directory: `/opt/nbfc/Configs/`  
Service settings: `/etc/NbfcService/`  
Service unit: `/etc/systemd/system/nbfc.service`  
Service sleep hook unit: `/etc/systemd/system/nbfc-sleep.service`  

Get the NBFC service log of the last 7 days:

```bash
journalctl -u nbfc --since "7 days ago"
```

Get the NBFC service sleep hook log of the last 7 days:

```bash
journalctl -u nbfc-sleep --since "7 days ago"
```
