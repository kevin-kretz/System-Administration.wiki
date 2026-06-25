## Helper Scripts
https://community-scripts.org/

## After Initial Install
1. Copy the [Post PVE Install script](https://community-scripts.org/scripts/post-pve-install) curl command
1. Paste the command into the PVE shell
1. Disable "Enterprise" repos
1. Enable "No subscription" repo
1. Disable "Subscription nag"
1. Update & reboot

## XZ files
1. Download the file using wget `wget {url}`
2. Unzip the file `unxz {filename}`

# Containers
Note: When in an enterprise environment with HA set up, you can't move containers between hosts, without shutting them down first. For this reason, it is suggested to run mission critical services on a VM in order to be able to transfer between hosts, without downtime.

## Container Templates
1. Log into the PVE shell.
1. Update the PVE Appliance Manager `pveam update`
1. List available templates `pveam available`

## Set up OCI (open container initiative) docker containers
1. Install UMOCI tool `apt install umoci`