#### Updating all packages to make sure update-manager-core is up to date 
```
sudo apt update
sudo apt upgrade
```

#### Rebooting after upgrade
```
sudo reboot
```

#### Opening backup ssh port incase of install failure 
```
sudo iptables -I INPUT -p tcp --dport 1022 -j ACCEPT
```

#### Commencing update
```
sudo do-release-upgrade
```
_Say yes to all prompts except for where it asks to choose between old and new files on the system, for these ones choose N (use old file)_