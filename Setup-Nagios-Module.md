Example: 
https://github.com/awaseroot/awaseroot/blob/master/puppet/modules/nagios3/manifests/init.pp





## Creating directory structure

 
![image](https://github.com/Hayden9993/group-d/assets/125922692/82161e25-42a9-470d-a516-1eb665ed7b0f)
 
  
## Manifest directory structure
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/02507f7f-e8ab-4b24-a149-2d2516e72863)

 
## Creating Classes

1. Installation of nagios


 The install class should create a nagios group and a nagios user. It should install the nagios3 package.
```
class nagios::install {
        package{ "nagios3":
        ensure=>present,
        }
        package { "apache2-utils":
                ensure => present,
        }
        user { "nagios":
        ensure => present,
        }
        group { "nagios":
        ensure => present,
        }
}
```
 
2. service.pp configuration

The service class should enable the nagios3 service and ensure that it is running. 
```
class nagios::service {
  service { "nagios3" :
    ensure => running,
    hasstatus => true,
    hasrestart => true,
    enable => true,
    require => Class["nagios::config"],
  }
 }

```
 
3. config.pp configuration
```
class nagios::config {
    file { "/etc/nagios3/nagios.cfg":
        ensure => present,
        source => "puppet:///modules/nagios/nagios.cfg",
        mode => "0444",
        owner => "root",
        group => "root",
        require => Class["nagios::install"],
        notify => Class["nagios::service"],
    }
    file { "/etc/nagios3/htpasswd.users":
        ensure => present,
        source => "puppet:///modules/nagios/htpasswd.users",
        mode => "0444",
        owner => "root",
        group => "root",
        require => Class["nagios::install"],
        notify => Class["nagios::service"],
    }
    file { "/etc/nagios3/conf.d":
        ensure => present,
        mode => "0775",
        owner => "root",
        group => "puppet",
        require => Class["nagios::install"],
        notify => Class["nagios::service"],

    }
}

```

4. Add classes to init.pp 
```
class nagios {
  include nagios::install, nagios::service, nagios::config
}
```

5. include nagios in production environment (site.pp) for management server
```
node 'mgmt-d.foo.org.nz' {
include sudo
include ntp_service
include nagios
package { 'vim' : ensure => present }
}
```

## Apply the module and testing the server 

![image](https://github.com/Hayden9993/group-d/assets/64877434/ec591cea-723d-4626-89ee-377af5d7db5d)

## Connecting to Nagios web server 



![image](https://github.com/Hayden9993/group-d/assets/64877434/4d0569c1-c693-4ba3-a9ba-0d94e732091c)


![image](https://github.com/Hayden9993/group-d/assets/64877434/af0d190b-d405-4195-900e-7bc79193b83a)


## Open RDP file by clicking on the google chrome option

![image](https://github.com/Hayden9993/group-d/assets/64877434/e47b9585-6353-4f1f-b630-7213f85e66c0)


![image](https://github.com/Hayden9993/group-d/assets/64877434/bfc2feb9-6e87-42c9-84cd-54d7b5dda269)


## You will enter in your student account and from there connect to the nagios account by http://<mgmt-ip> nagios3

![image](https://github.com/Hayden9993/group-d/assets/64877434/094d0a19-5a0d-4dc6-adc5-5e5183e5dd11)

## Successful Login  
![image](https://github.com/Hayden9993/group-d/assets/64877434/3bcc9364-f116-45bd-9d1d-07e1d9f4b3b5)
