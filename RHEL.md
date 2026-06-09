## Other
### Updates
To get updates, you only need to run:
``` bash 
sudo dnf upgrade
```
The packages will automatically `update` and then `upgrade`. It does both in a single command

### Flatpack
To add the Flatpack repo
``` bash
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```
### Firewall
#### Find denied ports
1. Turn on the firewall
```
systemctl start firewalld
```
2. Enable logging for all denied services
```
sudo firewall-cmd --set-logging-denied=all
```
3. Start the service that is being blocked
```
systemctl start example.service
```
4. Check the logs
```
jounralctl -xe | grep -i reject
```
5. Find the DPT (destination port)

#### Add exception to firewall
1. Add exception to firewall
```
sudo firewall-cmd --permanent --add-port=80/tcp
```
2. Reload firewall
```
sudo systemctl restart firewalld
```
3. Verify rules
```
sudo firewall-cmd --list-all
```

#### Service Profiles
1. Search for existing profiles 
```
sudo firewall-cmd --get-services | grep example.service
```

a. If it exists, enable the service

```
sudo firewall-cmd --permanent --add-service=example.service && sudo systemctl restart firewalld
```
2. Create service
```
sudo firewall-cmd --permanent --new-service=example.service --set-description="All ports for example"
```

3. Add port(s) to service
```
sudo firewall-cmd --permanent --service=example.service --add-port=80/tcp
```

4. Reload firewall
```
sudo systemctl restart firewalld
```

5. Enable the service
```
sudo firewall-cmd --permanent --add-service=example.service
```
