## Configure access to RPM repositories
``` bash
# Register with RedHat
sudo subscription-manager register --username <your-username> --password <your-password> --auto-attach

# Enable Standard RHEL Repositories
sudo subscription-manager repos --enable {repo_name}

# Add 3rd-Party Repos
sudo dnf install https://fedoraproject.org
```

## Create a local/custom repository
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
## Install and remove RPM software packages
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

## Configure access to Flatpak repositories
## Install and remove Flatpak software packages