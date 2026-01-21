## Updates
To get updates, you only need to run:
``` bash 
sudo dnf upgrade
```
The packages will automatically `update` and then `upgrade`. It does both in a single command

## Flatpack
To add the Flatpack repo
``` bash
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```