## Essential Tools
### Use input-output redirection (>, >>, |, 2>, etc.)
``` bash
ls > ls_output.txt # takes the output of ls and redirects them to the file ls_output.txt (Creates a new file if it doesn't exist, overwrites the file if it does exist.)
ls >> ls_output.txt # takes the output of ls and appends them to the bottom of ls_output.txt
ls /etc 1> ~/etc_contents.txt # takes the standard output (data stream 1) and stores it in a file etc_contents.txt
ls /etc 2> /dev/null # takes any errors (data stream 2) and outputs them to the location /dev/null (devices/null). This data is essentially not stored anywhere
cat ls_output.txt | grep "example" # Takes the output of the left command, and feeds it as the input for the second command.
wc -l < output.txt # output.txt is used as the input for the wc -l command
```

### Use grep and regular expressions to analyze text
``` bash
cat ls_output.txt | grep "example" # takes the output of cat ls_output.txt and searches for the keyword "example"

... | grep t[ah]i # searches for anything that matches tai or thi (would return both contained and anything)
... | grep [b-e] # matches anything that contains b, c, d, or e
... | grep [3-6] # matches anything that contains 3, 4, 5, or 6
... | grep [3-6u-w;] # matches 3, 4, 5, 6, u, v, w, or ;

... | grep [^A-Z0-9] # Matches items that do NOT contain A-Z or 0-9 (This is case specific, and would match lowercase letters)

... | grep A.. # matches anything that starts with A and any two characters afterwards
```

### Access remote systems using SSH
``` bash
ssh {username}@{host}

# Common flags

ssh -p 22 {username}@{host} # Use a specific port on the remote host
ssh -i ~/.ssh/id_rsa {username}@{host} # Use a specific identity file (private key)
ssh -t {username}@{host} systemctl status httpd # runs the command in a pseudo-terminal and immediately logs out of the system.

```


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
## Firewall
### Find denied ports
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

### Add exception to firewall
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

### Service Profiles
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
