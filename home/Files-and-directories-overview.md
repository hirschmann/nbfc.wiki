## Windows
|                                    | Path                                                |
| -----------------------------------| --------------------------------------------------- |
| Install directory                  | C:\Program Files (x86)\NoteBook FanControl\         |
| Configs directory                  | C:\Program Files (x86)\NoteBook FanControl\Configs\ |
| Service settings & logs            | C:\ProgramData\NbfcService\                         |  
| GUI client settings & logs         | _%userprofile%_\AppData\Roaming\NoteBookFanControl\ |
| GUI client settings (before 1.5.3) | _%userprofile%_\AppData\Roaming\StagWare\           |

<br>
Get the NBFC service's Event-Log entries of the last 7 days:

```powershell
Get-EventLog -LogName "Application" -Source "NoteBookFanControlService" -After $(Get-Date).AddDays(-7)
```

## Linux
|                         | Path                                   |
| ----------------------- | -------------------------------------- |
| Install directory       | /opt/nbfc/                             |
| Configs directory       | /opt/nbfc/Configs/                     |
| Service settings & logs | /etc/NbfcService/                      |
| Service unit            | /etc/systemd/system/nbfc.service       |
| Service sleep hook unit | /etc/systemd/system/nbfc-sleep.service |
<br>
Get the NBFC service's log of the last 7 days:

```bash
journalctl -u nbfc --since "7 days ago"
```

Get the NBFC service's sleep-hook log of the last 7 days:

```bash
journalctl -u nbfc-sleep --since "7 days ago"
```
