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
ssh -t {username}@{host} {command} # runs the command in a pseudo-terminal and immediately logs out of the system.

# Using private key

chmod 600 {/path/to/private.key} # OpenSSH will completely block connections if your private key file is readable by other users on your system

ssh -i {/path/to/private.key} {username}@{host} # Use a specific identity file (private key)

# Instead of typing the path to your private key every time, you can map the key to a specific host in your local OpenSSH configuration file
vi ~/.ssh/config

# Add this block
Host myserver
    HostName remote_host_ip_or_domain
    User username
    IdentityFile ~/.ssh/private_key

# Once saved you can simply use
ssh {host}
```

### Log in and switch users in multi-user targets
``` bash
su {username} # Switch users and keep environment variables
su {username} # Switch users and load new user's environment variables (Recommended)
su - # Switch to root user
sudo -u {username} {command} # Run a single command as another user without logging out
```

### Archive, compress, unpack, and uncompress files using tar, gzip, and bzip2
``` bash
# -c = create
# -x = extract
# -v = verbose
# -f = use archive file
# -z = gzip (fast compression, is standard)
# -j = bzip2 (better compression, takes longer)

# Create files
tar -cvf {archive_name}.tar {file_to_archive} # archive using tar
tar -czvf {archive_name}.tar.gz {file_to_archive} # archive using gzip
tar -cjvf {archive_name}.tar.bz2 {file_to_archive} # archive using bzip2

# Extract files
tar -xvf {archive_name}.tar # extract from tar
tar -xzvf {archive_name}.tar.gz # extract from gzip
tar -xjvf {archive_name}.tar.bz2 # extract from bzip2
```

### Create, delete, edit, copy, and move files and directories
``` bash
# Create files
touch {filename}

# Edit files
vi {filename} # Opens a file to edit (creates a new file if it doesn't exist)
# Once in vi, press i for insert mode and "standard" editing
# To save, press ESC to return to command mode
:wq

# Delete files
rm {filename}

# Create directory
mkdir {directory_name}

# Remove directory
rmdir {directory_name} # If directory is empty
rm -r {directory_name} # If directory has contents (will prompt for confirmation for each file)
rm -rf {directory_name} # If directory has contents (doesn't prompt for confirmation)

# Copy files
cp {file_being_copied} {path/to/new_file}
cp -r {directory_being_copied} {path/to/new_directory} # copies directory and all contents inside it

# Move files
mv {file_being_moved} {path/to/new_location}
mv -r {directory_being_moved} {path/to/new_location} # copies directory and all contents inside it
```

### Create hard and soft links
``` bash
# A hard link creates a direct replica pointer to the file’s underlying data block (inode) on the storage device
# A soft link acts as a shortcut pointing to the file path of the original asset.

ln {original_file} {hard_link}
ln -s {original_file} {soft_link}
```

### List, set, and change standard ugo/rwx permissions
``` bash
ls -l # Lists permissions

#  changing permissions numerically
chmod 640 {filename}
# Add up the numbers below to set the permission between 0-7, then set in order of user, group, other
# 4 - read (r)
# 2 - write (w)
# 1 - execute (x)

# The permissions are set in the following order - User, Group, Other

# Set permissions symbolically
# Broken into 3 sections: who, action, what
chmod u+r (user add read)
chmod g-w (group remove write)
chmod o=x (other set-to execute only)
chmod a=rwx (all set-to read, write, execute)
```

### Locate, read, and use system documentation including man, info, and files in /usr/share/doc
``` bash
# Most command documents can be found in /usr/share/doc/*

man {command} # opens the manual for the command
info {command} # opens info pages for the command

```

## Manage software
### Configure access to RPM repositories
``` bash
# Register with RedHat
sudo subscription-manager register --username <your-username> --password <your-password> --auto-attach

# Enable Standard RHEL Repositories
sudo subscription-manager repos --enable {repo_name}

# Add 3rd-Party Repos
sudo dnf install https://fedoraproject.org
```

### Create a local/custom repository
``` bash
# create a new .repo file
sudo vi /etc/yum.repos.d/my-local-repo.repo
```

**`my-local-repo.repo`**
```yml
[my-local-repo]
name=My Custom RPM Repository
baseurl=file:///path/to/your/rpm/directory
enabled=1
gpgcheck=0
```
### Install and remove RPM software packages
``` bash
# install software
dnf install {package_name} # from online repo
dnf install /path/to/package.rpm # from local .rpm file

rpm -ivh /path/to/package.rpm
rpm -uvh /path/to/package.rpm # upgrades if installed, installed if isn't already present
# -i = install
# -u = upgrade
# -v = verbose
# -h = hash mark progress bar

# remove software
dnf remove {package_name}
rpm -e {package_name}
# -e = erase
```

### Configure access to Flatpak repositories
### Install and remove Flatpak software packages


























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
