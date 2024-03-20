# Remove Partially Installed Packages
```
sudo apt-get autoclean
sudo apt-get clean
sudo apt-get autoremove
```

#### purge package
 
```
sudo dpkg -P nagios3
```
# Reset APT Configuration`
```
sudo mv /var/lib/dpkg/info /var/lib/dpkg/info_old
sudo mkdir /var/lib/dpkg/info
sudo apt-get update
```
# Check for syntax errors
```
sudo puppet parser validate /etc/puppetlabs/code/modules/ntp_service/manifests/init.pp
```
# Run it against init.pp to help identify potential issues
```
puppet-lint /etc/puppetlabs/code/modules/ntp_service/manifests/init.pp
```
