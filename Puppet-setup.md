# Giving management VM a hostname
 
![image](https://github.com/Hayden9993/group-d/assets/64877434/a8ba28ad-ecab-4cfa-a6a9-491b0aac66c3)
 
### Modified hosts file pointing to the puppetmaster mgmt-d

![image](https://github.com/Hayden9993/group-d/assets/125922692/9d2374bf-6a9c-474a-b2a0-74f4018b5e5d)

### Modified hostname file on db (same on mgmt with mgmt-d)

![image](https://github.com/Hayden9993/group-d/assets/125922692/108ed415-8dd9-4499-bbdf-32684a58ba6f)
 
---
 
# Installing puppet master

```
wget https://apt.puppetlabs.com/puppet6-release-bionic.deb
sudo dpkg -i puppet6-release-bionic.deb
sudo apt update

sudo apt-get install puppetserver
```

# Installing puppet agent

```
wget https://apt.puppetlabs.com/puppet6-release-bionic.deb
sudo dpkg -i puppet6-release-bionic.deb
sudo apt update

sudo apt-get install puppet-agent
```
