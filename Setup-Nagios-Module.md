Example: 
https://github.com/awaseroot/awaseroot/blob/master/puppet/modules/nagios3/manifests/init.pp





## Creating directory structure

 
![image](https://github.com/Hayden9993/group-d/assets/125922692/82161e25-42a9-470d-a516-1eb665ed7b0f)
 
## include nagios in production environment for management server
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/a38027ff-c780-49bd-842c-eec9318a2d00)
 
```
node 'mgmt-d.foo.org.nz' {
include sudo
include ntp_service
include nagios
package { 'vim' : ensure => present }
}
```
  
## Manifest directory structure
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/02507f7f-e8ab-4b24-a149-2d2516e72863)

 
## Creating Classes

* init.pp configuration
```
class nagios {
        include nagios::install, nagios::service, nagios::config
}
```
1. Installation of nagios


 The install class should create a nagios group and a nagios user. It should install the nagios3 package.
```
class nagios::install {
 # Prerequisite packages
 $prerequisite_packages = ['autoconf', 'gcc', 'libc6', 'make', 'wget', 'unzip', 'apache2', 'php', 'libapache2-mod-php7.2', 'libgd-dev']
 # Ensure the Nagios group exists
 group { 'nagios':
   ensure => present,
 }
 # Ensure the Nagios user exists and belongs to the Nagios group
 user { 'nagios':
   ensure  => present,
   gid     => 'nagios',
   require => Group['nagios'],
 }
 # Install prerequisite packages
 package { $prerequisite_packages:
   ensure => installed,
 }
 # Install the Nagios package (nagios3)
 package { 'nagios3':
   ensure => installed,
   require => Package['apache2'],
 }
}
```
 
2. service.pp configuration

The service class should enable the nagios3 service and ensure that it is running. When the service is running you
should be able to reach its web interface by visit http://<your server ip>/nagios3 with a web browser
```

```
 
## config.pp configuration
```

```
