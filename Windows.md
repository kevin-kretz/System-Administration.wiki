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






## Domain Controllers
### Setup
#### DC01
1. Install Windows Server
1. Change network adapter properties
   1. Set static IPv4
   1. Default gateway points to router
   1. Primary DNS point to DC02 IP
   1. Alternate DNS should be set to loopback `127.0.0.1`
   1. Disable IPv6
1. Rename PC
1. Add "Active Directory Domain Services" (Server Roles)
1. Promote to Primary Domain Controller

#### DC02
*Note: If setting up in VM, don't clone DC01. It will throw a set up error*
1. Install Windows Server
1. Rename PC
1. Change network adapter properties
   1. Set static IPv4
   1. Default gateway points to router
   1. Primary DNS point to DC01 IP
   1. Alternate DNS should be set to loopback `127.0.0.1`
   1. Disable IPv6
1. Join the domain
1. Install "Active Directory Domain Services"
1. Promoting to domain controller select Add to existing domain.
  a. add to existing domain
  a. copy settings from DC01
  *This should automatically configure failover settings if done correctly.*

#### Join Domain
1. Change network adapter properties to have Default Gateway and DNS server point to DC01 IP  (Leave Backup DNS empty)
1. Join domain

### Determine Primary / Failover status
1. Open `Active Directory Users and Computers`
2. Right click `[Domain Name]` > `Ooperations Masters...`


## Failover Clusters
[Microsoft - Create a failover cluster](https://learn.microsoft.com/en-us/windows-server/failover-clustering/create-failover-cluster)
1. Install the Failover Clustering feature on every server that you want to add as a cluster node
1. Run the Cluster Validation Wizard to validate the configuration
1. Run the Create Cluster Wizard to create the failover cluster
1. Create clustered roles to host cluster workloads





## Windows Subsystem for Linux (WSL)

`wsl --install`

Install the Fedora 42 distro, to use with WSL 

`wsl --install FedoraLinux-43`

Optional: List other available distros to use 

`wsl --list --online`

Run a WSL Fedora container 

`wsl -d FedoraLinux-43`



## Troubleshooting
### Unblock files that came from another computer
Unblock a single file:

`Unblock-File -Path C:\Users\Timmy\test.txt`

Unblock an entire directory:

`Get-ChildItem -Path C:\Users\Timmy\ | Unblock-File`

Unblock an entire directory recursively:

`Get-ChildItem -Path C:\Users\Timmy\ -Recurse | Unblock-File`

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