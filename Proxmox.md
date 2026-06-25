## Helper Scripts
https://community-scripts.org/

## After Initial Install
1. Copy the [Post PVE Install script](https://community-scripts.org/scripts/post-pve-install) curl command
1. Paste the command into the PVE shell
1. Disable "Enterprise" repos
1. Enable "No subscription" repo
1. Disable "Subscription nag"
1. Update & reboot

## Container Templates
1. Log into the PVE shell.
1. Update the PVE Appliance Manager `pveam update`
1. List available templates `pveam available`

## Set up docker containers
1. Install UMOCI tool `apt install umoci`