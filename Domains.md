## Domain Controllers
### Setup
#### DC01
1. Install Windows Server
1. Set Static IP address
1. Rename PC
1. Add "Active Directory Domain Services" (Server Roles)
1. Promote to Primary Domain Controller

### DC02
*Note: If setting up in VM, don't clone DC01. It will throws a set up error*
1. Install Windows Server
1. Rename PC
1. Change network adapter properties
   1. Set static IPv4
   1. Default Gateway and DNS server point to DC01 IP (Leave Backup DNS empty)
   1. Disable IPv6
1. Join the domain
1. Install "Active Directory Domain Services"
1. Promoting to domain controller select Add to existing domain.
  a. add to existing domain
  a. copy settings from DC01
  *This should automatically configure failover settings if done correctly.*

### DNS Settings
If the only domain controller on the domain (not recommended), Primary DNS should be set to `127.0.0.1`
In joining a domain with at least one other domain controller, Primary DNS should be set to the IP address of the other domain controller, and use the loopback address `127.0.0.1` as the Alternate DNS setting.

### Determine Primary / Failover status
1. Open `Active Directory Users and Computers`
2. Right click `[Domain Name]` > `Ooperations Masters...`

## Workstations
### Join Domain
1. Change network adapter properties to have Default Gateway and DNS server point to DC01 IP  (Leave Backup DNS empty)
1. Join domain