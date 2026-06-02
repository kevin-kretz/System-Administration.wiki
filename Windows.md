## Active Directory
### Create User
1. Open `Active Directory Users and Computers`
1. Right click on `[Domain Name]` > `New` > `User`

### Create Group
1. Open `Active Directory Users and Computers`
1. Right click on `[Domain Name]` > `New` > `Group`

### Create Group Policy
1. On primary domain controller (see [Determine Primary / Failover status](###-Determine-Primary-/-Failover-status)) open `Group Policy Management`
1. Expand `[Forrest]` > `Domains` > `[Domain Name]` > Right click `Group Policy Objects` > `New`
1. Give GPO name (e.g. [Domain Name GPO])
1. Right click `[New GPO name]` > `Edit...`
1. Right click `[Domain Name]` > `Link an Existing GPO...`
  a. Select `[New GPO name]` > `OK`
1. Right click `[New GPO name]` > `GPO Status` > `Enabled`

### Update Group Policy Settings
1. From Client PC, open command prompt
2. Run `gpupdate /force`

### Add Share Drive
1. Update folder / drive share permissions
  a. in File Explorer, navigate to folder / drive, right click on folder / drive > `Properties`
  a. select `Properties` tab > `Advanced Sharing`
    - Check `Share this folder`
    - Give name to share drive
    - Select `Permissions`
    - Select `Add...`
      1. Enter name of group to share folder / drive with (e.g. Domain Users)
      1. select  `Check Names`
      1. select  `OK`
    - In Allow section, select `Change` permission checkbox
1. Update folder / drive NTFS permissions
  a. in File Explorer, navigate to folder / drive, right click on folder / drive > `Properties`
  a. select `Security` tab
  a. select `Edit...`
    - Select `Add...`
      1. Enter name of group to share folder / drive with (e.g. Domain Users)
      1. select  `Check Names`
      1. select  `OK`
    - Remove unnessary users (e.g. Everyone)
    - In Allow section, select `Modify` permission checkbox
1. [Create Group Policy](###-Create-Group-Policy)
1. Expand `User Configuration` > `Preferences` > `Windows Settings` > select `Drive Maps`
1. Right click in blank area > `New` > `Mapped Drive`
   a. set `Action` to `Update`
   a. set `Location:` to the file path of the shared drive / folder
   a. set name of shared drive / folder in  `Label as:`
   a. select drive letter from drop down
   a. set `Hide/Show this drive` to `Show this drive`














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