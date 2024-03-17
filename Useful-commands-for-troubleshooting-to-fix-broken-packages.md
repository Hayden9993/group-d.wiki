# Remove Partially Installed Packages
```
sudo apt-get autoclean
sudo apt-get clean
sudo apt-get autoremove
```
# Reset APT Configuration
sudo mv /var/lib/dpkg/info /var/lib/dpkg/info_old
sudo mkdir /var/lib/dpkg/info
sudo apt-get update
```