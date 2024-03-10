# Giving management VM a hostname
 
![image](https://github.com/Hayden9993/group-d/assets/64877434/a8ba28ad-ecab-4cfa-a6a9-491b0aac66c3)
 
### Modified hosts file pointing to the puppetmaster mgmt-d
 
*hosts and hostname files found at /etc*
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/9d2374bf-6a9c-474a-b2a0-74f4018b5e5d)

### Modified hostname file on db (same on mgmt with mgmt-d)

![image](https://github.com/Hayden9993/group-d/assets/125922692/108ed415-8dd9-4499-bbdf-32684a58ba6f)
 
---
 
# Installing puppetserver

*Make sure before installing that no other versions of puppet exist on the machine*

```
sudo wget https://apt.puppetlabs.com/puppet6-release-bionic.deb
sudo dpkg -i puppet6-release-bionic.deb
sudo apt update

sudo apt-get install puppetserver
sudo systemctl start puppetserver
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
 
# Puppet-agent config setup
*puppet.conf is found at ```/etc/puppet/puppet.conf```*
 
##### server config
```
[main]
ssldir = /var/lib/puppet/ssl
certname = mgmt-d.foo.org.nz
server = mgmt-d

[master]
vardir = /var/lib/puppet
cadir  = /var/lib/puppet/ssl/ca
dns_alt_names = puppet
```
 
###### agent config
 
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
 
# Installing puppet agent

```
wget https://apt.puppetlabs.com/puppet6-release-bionic.deb
sudo dpkg -i puppet6-release-bionic.deb
sudo apt update

sudo apt-get install puppet-agent
export PATH=/opt/puppetlabs/bin:$PATH$ sudo systemctl
```

*If you are having issues with the puppet service being masked use: ```systemctl unmask puppet```* 



