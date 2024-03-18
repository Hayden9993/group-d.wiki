# Issues we've faced
 While testing on db server it is giving me this 
```
Error: Could not retrieve catalog from remote server: Error 500 on SERVER: Server Error: Language validation logged 3 errors. Giving up (file: /etc/puppetlabs/code/modules/ntp_service/manifests/init.pp) on node mgmt-c.foo.org.nz
```

![image](https://github.com/Hayden9993/group-d/assets/64877434/b9e23170-b4cb-468e-90c9-bcd5a93f1e32)

# While testing on mgmt server

![MicrosoftTeams-image](https://github.com/Hayden9993/group-d/assets/64877434/d32b63e8-9460-4d17-932d-253af65f4efb)

# Troubleshooting!
Tried commands on this page and the testing worked
https://github.com/Hayden9993/group-d/wiki/Useful-commands-for-troubleshooting-to-fix-broken-packages

# Solution!

First print all the error messages using the command: 
 sudo less /var/log/puppetlabs/puppetserver/puppetserver.log


![image](https://github.com/Hayden9993/group-d/assets/64877434/508c0f0a-6d9a-48fd-bcd3-893b3414a58a)


* Add namespaces to the classes in init.pp
```
class ntp_service {
  # Include the classes with separate names to avoid conflicts
  class { 'ntp_service::install': }
  class { 'ntp_service::config': }
  class { 'ntp_service::service': }
}

# Define the classes with separate names within the ntp_service module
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

# Notify the user
Not getting the output as mentioned in the lab but ntp is running 

![image](https://github.com/Hayden9993/group-d/assets/64877434/fbe5b149-0139-4dc9-9ae4-fd1f03ba0a7c)

# Solution to get the ntp service running message
 Change the script code to this at the end of the init.pp file
```
class ntp_service::notify {
  exec { 'check_ntp_status':
    command     => '/bin/systemctl is-active ntp',
    refreshonly => true,
    logoutput   => true,
    notify      => Notify['ntp_status'],
  }

  exec { 'notify_ntp_status':
    command     => '/bin/systemctl is-active ntp',
    refreshonly => true,
    logoutput   => true,
    subscribe   => Exec['check_ntp_status'],
    notify      => Notify['ntp_status'],
  }

  notify { 'ntp_status':
    message  => 'NTP service is running',
    withpath => false,
    subscribe => Exec['notify_ntp_status'],
  }
}
```
# Got the message with ntp service running 

![image](https://github.com/Hayden9993/group-d/assets/64877434/219068cb-aa02-4680-8b20-6b6b1caa3920)


