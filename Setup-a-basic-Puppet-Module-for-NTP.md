# Module Setup
###  Module structure for the ntp_service module in the /etc/puppet/code/modules
```
sudo mkdir -p /etc/puppetlabs/code/modules/ntp_service/{manifests,files,templates}

ntp_service
ntp_service/manifests
ntp_service/files
ntp_service/templates
```

![image](https://github.com/Hayden9993/group-d/assets/64877434/4b04352a-4ec8-4cbd-8d63-08aead62468b)



# Create an init.pp file inside the manifests subdirectory

sudo touch /etc/puppetlabs/code/modules/ntp_service/manifests/init.pp

![image](https://github.com/Hayden9993/group-d/assets/64877434/633a4def-3ea8-461e-86ca-1538a50874ce)

# Define the Module Manifest
### init.pp file 
```
class ntp_service {
  class { 'ntp_service::install': }
  class { 'ntp_service::config': }
  class { 'ntp_service::service': }
}

class ntp_service::install {
  package { 'ntp':
    ensure => present,
  }
}

class ntp_service::config {
  if $hostname == 'mgmt-c' {
    $restrict = "restrict 10.25.0.0 mask 255.255.0.0 nomodify notrap"
    $server = "server 127.127.1.0"
    $fudge = "127.127.1.0 stratum 10"
  } else {
    $restrict = ''
    $server = "server mgmt-c.foo.org.nz prefer"
    $fudge = ''
  }

  file { '/etc/ntp.conf':
    ensure => present,
    owner => 'root',
    group => 'root',
    mode => '0444',
    content => template("ntp_service/ntp.conf.erb"),
  }
}

class ntp_service::service {
  service { 'ntp':
    ensure => running,
    enable => true,
  }
}
```


# Template files
Retrieve the ntp.conf.erb file directly from the OE2 GitHub repository
```
git clone https://github.com/OlayinkaOP/OE2.git
```
# Copy it into the templates subdirectory of the ntp module
```
sudo cp ntp.conf.erb /etc/puppetlabs/code/modules/ntp_service/templates/
```
# Check that the ntp.conf.erb file is there
![image](https://github.com/Hayden9993/group-d/assets/64877434/56533087-2636-4cb1-adea-b9eb5db74463)

# Applying the Module 
* Add one line to the end of the site.pp file, /etc/puppetlabs/code/environments/production/manifests/site.pp , include ntp_service

![image](https://github.com/Hayden9993/group-d/assets/64877434/671d7ea7-a7df-49f4-a14e-797fc1008d25)


# Run the puppet agent (lab says we should alias it)
```
 sudo /opt/puppetlabs/puppet/bin/puppet agent --server=mgmt-d --no-daemonize --verbose --onetime
```

* Note: The alias to this is connect_puppet_agent, the alias test_puppet_agent is for this command: sudo /opt/puppetlabs/puppet/bin/puppet agent --test. look for aliases documentation on: https://github.com/Hayden9993/group-d/wiki/Creating-aliases

# Testing the puppet agent 

![image](https://github.com/Hayden9993/group-d/assets/64877434/c735adaa-93fc-4144-a174-07b6ef4b6d2e)

# Connect the agent

![image](https://github.com/Hayden9993/group-d/assets/64877434/43458a2c-1fc4-4b1e-a836-b8bc28db57ee)

# Notify the user
Inside the init.pp file, add class { 'ntp_service::notify': }
```
class ntp_service::notify {
  exec { 'check_ntp_status':
    command     => '/usr/sbin/service ntp status',
    refreshonly => true,
    logoutput   => true,
    notify      => Notify['ntp_status'],
  }

  notify { 'ntp_status':
    message  => inline_template('<% if @status == "running" -%>NTP service is running<% else -%>NTP service is not running<% end -%>'),
    withpath => false,
    subscribe => Exec['check_ntp_status'],
  }
}
```
* Should look like this:

![image](https://github.com/Hayden9993/group-d/assets/64877434/1924dcb3-23b1-4c63-88a5-17e238dbd4f1)

# Run test_puppet_agent on management server 

![image](https://github.com/Hayden9993/group-d/assets/64877434/f072409b-dc7d-4572-a27b-d69b4bdd905c)

# Run test_puppet_agent on database server 

![image](https://github.com/Hayden9993/group-d/assets/64877434/d71ef79a-2bd7-47ac-8d22-e9862d05950b)



