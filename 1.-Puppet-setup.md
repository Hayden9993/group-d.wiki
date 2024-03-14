# Giving management VM a hostname
 
![image](https://github.com/Hayden9993/group-d/assets/64877434/a8ba28ad-ecab-4cfa-a6a9-491b0aac66c3)
 
### Modified hosts file pointing to the puppetmaster mgmt-d
 
*hosts and hostname files found at /etc*
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/9d2374bf-6a9c-474a-b2a0-74f4018b5e5d)

### Modified hostname file on db (same on mgmt with mgmt-d)

![image](https://github.com/Hayden9993/group-d/assets/125922692/108ed415-8dd9-4499-bbdf-32684a58ba6f)
 
---
 
# Installing puppetmaster

*Make sure before installing that no other versions of puppet exist on the machine*

```
sudo wget https://apt.puppetlabs.com/puppet6-release-bionic.deb
sudo dpkg -i puppet6-release-bionic.deb
sudo apt update

sudo apt-get install puppetmaster
sudo systemctl start puppetmaster
export PATH=/opt/puppetlabs/bin:$PATH
```
 
# Puppet-server config setup
*puppet.conf is found at ```/etc/puppetlabs/puppet/puppet.conf```*
 
```
[main]
certname = mgmt-d.foo.org.nz
# This file can be used to override the default puppet settings.
# See the following links for more details on what settings are available:
# - https://puppet.com/docs/puppet/latest/config_important_settings.html
# - https://puppet.com/docs/puppet/latest/config_about_settings.html
# - https://puppet.com/docs/puppet/latest/config_file_main.html
# - https://puppet.com/docs/puppet/latest/configuration.html
[server]
vardir = /opt/puppetlabs/server/data/puppetserver
logdir = /var/log/puppetlabs/puppetserver
rundir = /var/run/puppetlabs/puppetserver
pidfile = /var/run/puppetlabs/puppetserver/puppetserver.pid
codedir = /etc/puppetlabs/code
```
 
# Installing puppet agent

```
wget https://apt.puppetlabs.com/puppet6-release-bionic.deb
sudo dpkg -i puppet6-release-bionic.deb
sudo apt update

sudo apt-get install puppet-agent
export PATH=/opt/puppetlabs/bin:$PATH$ sudo systemctl
```

*If you are having issues with the puppet service being masked use: ```systemctl unmask puppet```* 
 
# Puppet-agent config setup
*puppet.conf is found at ```/etc/puppetlabs/puppet/puppet.conf```*
 
```
[main]
ssldir = /var/lib/puppet/ssl
certname = db-d.foo.org.nz
server = mgmt-d

[master]
vardir = /var/lib/puppet
cadir  = /var/lib/puppet/ssl/ca
dns_alt_names = puppet
```
 
# Create site.pp
```
cd /etc/puppet
sudo mkdir code
cd code
sudo mkdir environments
cd environments
sudo mkdir production
cd production
sudo mkdir manifests
cd manifests
sudo touch site.pp
```

# Cleanup/Troubleshooting for Master and Agent
```
sudo apt-get remove --purge puppet puppetmaster/Agent
sudo apt-get autoremove
```
# Regenerate the CA and Certificates on server 
```
sudo puppetserver ca clean --all
sudo rm -rf /etc/puppetlabs/puppet/ssl/*
sudo systemctl restart puppetserver
```
#  Clear Agent SSL Certificates
```
sudo systemctl stop puppet
sudo rm -rf /etc/puppetlabs/puppet/ssl/*
## Restart the Puppet agent and trigger a new certificate signing request (CSR):
sudo puppet agent -t
```
# Updating the /etc/hosts file to map hostnames to IP addresses
```
<IP_address_of_Puppet_server> mgmt-d.foo.org.nz
```

# Connecting the agent to the puppetmaster

sudo /opt/puppetlabs/puppet/bin/puppet agent --test

![22](https://github.com/Hayden9993/group-d/assets/64877434/f0b2a7a6-e9dd-4160-8cef-e9e1044c4273)



# List the signing requests and sign the agent's key:
```
sudo puppetserver ca list
sudo puppetserver ca sign --all
```



![11](https://github.com/Hayden9993/group-d/assets/64877434/59835be7-9527-4f77-a291-52697b580a5a)

# Ensure Vim is Not Installed on the DB Server
```
sudo apt remove vim -y
## The -y flag automatically answers 'yes' to prompt
```

# Edit the site.pp File on Puppetmaster
```
sudo vim /etc/puppetlabs/code/environments/production/manifests/site.pp

node 'db-d.foo.org.nz' {
  package { 'vim':
    ensure => present,
  }
}
```

# Apply the Configuration on the DB Server
```
sudo /opt/puppetlabs/puppet/bin/puppet agent --test
```
# Verify the Installation

dpkg -l | grep vim


![Screenshot 2024-03-11 215517](https://github.com/Hayden9993/group-d/assets/64877434/6f0c27f3-dd4d-41ff-adca-50907fa58399)



