# Remove Partially Installed Packages
 
#### clean and remove failed packages
 
```
sudo apt-get autoclean
sudo apt-get clean
sudo apt-get autoremove
```

#### purge package
 
```
sudo apt-get purge
```
# Reset APT Configuration`
```
sudo mv /var/lib/dpkg/info /var/lib/dpkg/info_old
sudo mkdir /var/lib/dpkg/info
sudo apt-get update
```
# Check .pp file for syntax errors
```
sudo puppet parser validate /etc/puppetlabs/code/modules/ntp_service/manifests/init.pp
```
# linting init.pp to help identify potential issues
```
puppet-lint /etc/puppetlabs/code/modules/ntp_service/manifests/init.pp
```

# Test/apply puppet config
```
sudo /opt/puppetlabs/puppet/bin/puppet agent --test
```
##### or use alias to perform the same command on management server
```
test_puppet_agent
```
