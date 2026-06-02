## Troubleshooting
### Can't log into any local accounts on a server
1. Mount Windows.iso to computer
1. Repair Computer
1. Troubleshooting
1. Command prompt

`cd C:\Windows\System32`

`ren utilman.exe utilman.exe.old`

`copy cmd.exe utilman.exe`

1. Reboot the computer
1. Click Accessability icon in the bottom right, to open command prompt

`net user {username} {newPassword}`