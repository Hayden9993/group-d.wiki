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
  
_When this prompt appears:_
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/c4f6cf2f-e7a0-45e7-8d62-e182888aeea9)
  
_Make sure to select the highlighted option in the image or ssh could fail to work_
  
After restarting and reconnecting to the machine you should see the newly upgraded ubuntu version.
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/80f9b304-105f-4e91-9601-62ca4fb8afd8)
