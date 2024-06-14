### Step 1: keep SSH Updated

#### make new puppet module directory in mgmt server ```/etc/puppetlabs/code/modules``` and make new init.pp file in that directory
```
sudo mkdir update_ssh
cd update_ssh
sudo mkdir files
sudo mkdir manifests

cd manifests 
sudo touch init.pp
```
#### inside init.pp
```
class update_ssh {

  # Ensure grep is installed
  package { 'grep':
    ensure => installed,
  }

  # Ensure the apt package list is up to date
  exec { 'apt_update':
    command   => '/usr/bin/apt-get update',
    path      => ['/usr/local/sbin', '/usr/sbin', '/sbin', '/usr/local/bin', '/usr/bin', '/bin'],
    unless    => 'test $(find /var/lib/apt/periodic/update-success-stamp -mtime -1 -print)',
    logoutput => true,
    require   => Package['grep'],
  }

  # Ensure the openssh-server package is updated
  package { 'openssh-server':
    ensure  => latest,
    require => Exec['apt_update'],
  }

  # Upgrade all other packages on the system
  exec { 'apt_upgrade':
    command     => '/usr/bin/apt-get upgrade ssh -y',
    path        => ['/usr/local/sbin', '/usr/sbin', '/sbin', '/usr/local/bin', '/usr/bin', '/bin'],
    unless      => '/usr/bin/apt-get upgrade --just-print | /bin/grep "0 upgraded"',
    logoutput   => true,
    require     => Exec['apt_update'],
  }

  # Log a message indicating the update is complete
  notify { 'SSH update and system upgrade complete':
    require => Exec['apt_upgrade'],
  }
}
```

* Apply update_ssh module on all the servers inside ``` sudo vim /etc/puppetlabs/code/environments/production/manifests/site.pp ```

![image](https://github.com/Hayden9993/group-d/assets/64877434/13192f68-cde8-4326-93c9-071aa653c543)

### Then perform a test for all 4 servers (should give no errors) (these tests are taken after making the disbale_root_login changes)
```
sudo /opt/puppetlabs/puppet/bin/puppet agent --test
```

![image](https://github.com/Hayden9993/group-d/assets/64877434/def604b1-942b-4c09-a29a-03c584e8fd35)

![image](https://github.com/Hayden9993/group-d/assets/64877434/1b979003-72e5-4cef-b66f-f7b963899cc9)

![image](https://github.com/Hayden9993/group-d/assets/64877434/f7a83364-d34e-41dd-b1a4-c08d7c771f77)

![image](https://github.com/Hayden9993/group-d/assets/64877434/90689304-7101-45de-a132-b0e108423fc3)

![image](https://github.com/Hayden9993/group-d/assets/64877434/368c0ea4-7ea0-4277-877b-482ff8564aaa)

### Step 2: Disable root Login

**** Improtant! Make a backup: sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak****

#### make new puppet module directory in mgmt server ```/etc/puppetlabs/code/modules``` and make new init.pp file in that directory
```
sudo mkdir ssh_disable_root_login 
cd ssh_disable_root_login
sudo mkdir files
sudo mkdir manifests

cd manifests 
sudo touch init.pp
```
#### inside init.pp
```
class ssh_disable_root_login (
  Boolean $disable_root_login = true,
) {
  service { 'ssh':
    ensure => running,
    enable => true,
    require => Package['openssh-server'],
  }

  $permit_root_login = if $disable_root_login {
    'no'
  } else {
    'yes'
  }

  augeas { 'disable_root_login':
    context => '/files/etc/ssh/sshd_config',
    changes => [
      "set PermitRootLogin ${permit_root_login}",
    ],
    onlyif  => "match PermitRootLogin[. = '${permit_root_login}'] size == 0",
    require => Package['openssh-server'],
    notify  => Service['ssh'],
  }
}
```

* Apply include ssh_disable_root_login module on all the servers inside ``` sudo vim /etc/puppetlabs/code/environments/production/manifests/site.pp ```

![image](https://github.com/Hayden9993/group-d/assets/64877434/7dc8a98d-bac0-4ac9-9354-4129964605fe)


* The screenshots for the testes are above 

### Step 3: Enable fail2ban

#### make new puppet module directory in mgmt server ```/etc/puppetlabs/code/modules``` and files as shown in the screenshot below 
```
sudo mkdir fail2ban
cd fail2ban
sudo mkdir files
sudo mkdir manifests
sudo mkdir templates
```

![image](https://github.com/Hayden9993/group-d/assets/64877434/88fcc418-84c1-4cf1-a687-5fc6509d0b39)

#### inside config.pp
```
class fail2ban::config {
  file { '/etc/fail2ban/jail.local':
    ensure  => 'file',
    content => template('fail2ban/jail.local.erb'),
    require => Package['fail2ban'],
  }
}
```

#### inside install.pp 
```
class fail2ban::install {
  package { 'fail2ban':
    ensure => 'present',
  }
}
```

#### inside service.pp
```
class fail2ban::service {
  service { 'fail2ban':
    ensure    => 'running',
    enable    => true,
    require   => [Package['fail2ban'], File['/etc/fail2ban/jail.local']],
  }
}
```

#### inside init.pp
```
class fail2ban {
        include fail2ban::install
        include fail2ban::config
        include fail2ban::service
}
```

#### inside templates/in jail.local.erb
```
[DEFAULT]
bantime  = 600
findtime  = 600
maxretry = 5
ignoreip = 127.0.0.1/8

[sshd]
enabled  = true
port     = ssh
filter   = sshd
logpath  = /var/log/auth.log
maxretry = 5
bantime  = 360
```


* Apply fail2ban module on all the servers inside ``` sudo vim /etc/puppetlabs/code/environments/production/manifests/site.pp ``` and perform a test again 
```
sudo /opt/puppetlabs/puppet/bin/puppet agent --test

```
![image (1)](https://github.com/Hayden9993/group-d/assets/64877434/9acccb8f-0d6f-4939-895f-f9b7545f6ac4)


![image (2)](https://github.com/Hayden9993/group-d/assets/64877434/05e9a01e-3b53-4ec1-9fd6-069d38f9a37c)

### Step 4: Disable Password Authentication and Enable Public Key Authentication

#### make new puppet module directory in mgmt server ```/etc/puppetlabs/code/modules``` and make new init.pp file in that directory
```
sudo mkdir ssh_disable_password_auth
cd ssh_disable_password_auth
sudo mkdir files
sudo mkdir manifests

cd manifests 
sudo touch init.pp
```
#### inside init.pp
```
class ssh_disable_password_auth (
  Boolean $disable_password_auth = true,
) {
  $password_auth = if $disable_password_auth {
    'no'
  } else {
    'yes'
  }

  augeas { 'disable_password_auth':
    context => '/files/etc/ssh/sshd_config',
    changes => [
      "set PasswordAuthentication ${password_auth}",
    ],
    onlyif  => "match PasswordAuthentication[. = '${password_auth}'] size == 0",
    require => Package['openssh-server'],
    notify  => Service['ssh'],
  }

  # enable PubkeyAuthentication
   augeas { 'enable_pubkey_auth':
    context => '/files/etc/ssh/sshd_config',
    changes => [
      'set PubkeyAuthentication yes',
    ],
    onlyif  => "match PubkeyAuthentication[. = 'yes'] size == 0",
    require => Package['openssh-server'],
    notify  => Service['ssh'],
  }
}
```

* Apply ssh_disable_password_auth module on all the servers inside ``` sudo vim /etc/puppetlabs/code/environments/production/manifests/site.pp ``` and perform a test again 
```
sudo /opt/puppetlabs/puppet/bin/puppet agent --test

```

### Generating keys

#### smitht7 on gateway
  
```
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDIlZYbrO/oeH74tP/bDgcn3cWgPWuXMCN7rQJgJR6WON4TxY/xZRQ110sz7dpdhLD/o5ddipaz8NycTDNtGpsYgSP25wcwfIPN3BEl4zF/ezhtEyDp8Z+s9VVzgNFhhUjJdduBTzABT03zTXBJHmBYOIa96H2AmVUFwz6+gwrTHA4ttyVyM4mIdwnOjxT7d8fqBBZ4QtFnpxpnSNGkbT5q/EumC2D1IPL1IoAhUnHfwIS3pX6N13hTlCN2skEfXCqrSG2PBHPRQJ6Ov49mVcMT4Alseb2oHJCxTtYfr9cK6e1QD2phvkL6cwHwJ0XkO/vmBNsceixhV849d4r+Tij6LuCJlB0u5NMblSedll5uGKzRrQd3/kwWupggCIiNLMboDih5JT7icM6POOO2/ry/7yVEBX5G8poAwyjcH7WfT8BepjA7TjxYpteBdmOTHT1mk4c9RjUvJfTBHXmPL1txNlcPi73RREJ+HExI2nPLKUfcdC2T2d06K3DsQgEfi+M= smitht7@fthictedge01
```

#### kaurr22 on gateway

```
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDnRbke0uTcb30UjCXOxwaP8J6HXXjqlmk6/8XdetwbvDFa4s3b93m7AZAxSk8dveWF58SIOQDH8JkBhyA2e6Z6pb1JrUyDrlo5vH7erdr7Z/x7mwbx+xcHHNkEfuYpHLswBfX/G0t0kNYoaWi3XB10Ukk0RO3BcVamOokakHetObgK/KbX5V6JM3OxNVCLCEiydm9mq/hI/sXyCcCuDME5+C9IDpFcda8YmVHi5f4HOW3V5rozMhAuuQEQXyOcaMZK9dX9NxBxefIknW4Ts5DspH9oylVF6raWU8Zcj3UTC9jKEFfGLGL0Auz0ystmL/w7fst668aXURupsSq1bu05NBQVVrzVpbWlSQSjfmPisAAFC08jV7qRV3pC4vsbclrRSCVYOh6sr6aXVSN56LuLgvtpCR3Ww24v0/wgjbGhiPd2mnu7PPMFAxvYRZb70MedPP5972OWHT2zUzoNIJohpLTOWpdR3y+XocD3h3//oMCPlizB/PdXTNB806pOca0= kaurr22@fthictedge01
```

### Modifying authorized keys

#### adding smitht7 and kaur22 gateway pub keys to management server
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/912461cb-50c3-4ce5-97a8-8c7d36689471)
  
### Changing permissions to ssh keys on all systems

```
sudo chmod 600 ~/.ssh/id_rsa
sudo chmod 644 ~/.ssh/id_rsa.pub
```

### Step 5 : Regularly monitor ssh logs

* This step is already configured here: https://github.com/Hayden9993/group-d/wiki/%23930:-Create-a-Nagios-Check-to-Monitor-SSH-Logs


### Step 6: Applying UFW rules to limit ssh access

#### make new puppet module directory in mgmt server ```/etc/puppetlabs/code/modules``` and files as shown in the screenshot below 
```
sudo mkdir ssh_allowusers
cd ssh_allowusers
sudo mkdir files
sudo mkdir manifests
sudo mkdir templates
```

![image](https://github.com/Hayden9993/group-d/assets/64877434/5d73592e-d91f-486e-abf3-29c754316096)

![image](https://github.com/Hayden9993/group-d/assets/64877434/47bc6f32-646a-4369-aa9a-fb9abdd3bed6)

#### inside init.pp 
```
class ssh_allowusers {
  file { '/etc/ssh/sshd_config':
    ensure  => file,
    content => template('ssh_allowusers/sshd_config.erb'),
    notify  => Service['ssh'],
  }
}
```

#### inside template/ inside sshd_config.erb (copy the content from this file ``` sudo cat /etc/ssh/sshd_config``` to the template file)```
```
#GSSAPIAuthentication no
#GSSAPICleanupCredentials yes
#GSSAPIStrictAcceptorCheck yes
#GSSAPIKeyExchange no
 
# Set this to 'yes' to enable PAM authentication, account processing,
# and session processing. If this is enabled, PAM authentication will
# be allowed through the ChallengeResponseAuthentication and
# PasswordAuthentication.  Depending on your PAM configuration,
# PAM authentication via ChallengeResponseAuthentication may bypass
# the setting of "PermitRootLogin without-password".
# If you just want the PAM account and session checks to run without
# PAM authentication, then enable this but set PasswordAuthentication
# and ChallengeResponseAuthentication to 'no'.
UsePAM yes
 
#AllowAgentForwarding yes
#AllowTcpForwarding yes
#GatewayPorts no
X11Forwarding yes
#X11DisplayOffset 10
#X11UseLocalhost yes
#PermitTTY yes
PrintMotd no
#PrintLastLog yes
#TCPKeepAlive yes
#UseLogin no
#PermitUserEnvironment no
#Compression delayed
#ClientAliveInterval 0
#ClientAliveCountMax 3
#UseDNS no
#PidFile /var/run/sshd.pid
#MaxStartups 10:30:100
#PermitTunnel no
#ChrootDirectory none
#VersionAddendum none
 
# no default banner path
#Banner none
 
# Allow client to pass locale environment variables
AcceptEnv LANG LC_*
 
# override default of no subsystems
Subsystem sftp  /usr/lib/openssh/sftp-server
 
# Example of overriding settings on a per-user basis
#Match User anoncvs
#       X11Forwarding no
#       AllowTcpForwarding no
#       PermitTTY no
#       ForceCommand cvs server
 
# CLOUD_IMG: This file was created/modified by the Cloud Image build process
ClientAliveInterval 120
PermitRootLogin no
PubkeyAuthentication yes
```

* Add this 

![image](https://github.com/Hayden9993/group-d/assets/64877434/34f6cf93-29ae-4493-81e9-b63a801b2cf9)


* Apply ssh_allowusers module on all the servers inside ``` sudo vim /etc/puppetlabs/code/environments/production/manifests/site.pp ``` and perform a test again 
```
sudo /opt/puppetlabs/puppet/bin/puppet agent --test

```

![image](https://github.com/Hayden9993/group-d/assets/64877434/cb99b4d4-de43-4f30-bee1-9679b1de47c2)


#### db server

```
sudo ufw allow from 10.2.0.4
```

#### backup server
```
sudo ufw allow from 10.2.0.4
sudo ufw allow from 10.2.0.7
```

#### app server
```
sudo ufw allow from 10.2.0.4
sudo ufw allow from 10.2.0.7
```
  
_ufw not applied to management server as we dont have access to gateway's external ip so cannot create a rule for it_

### Tools and Systems Used
* Puppet for automation
* UFW for firewall management
* OpenSSL for generating keys

### Challenges Faced
* Configuring Puppet modules correctly to apply security settings across all servers.
* Ensuring that all servers have the correct settings without causing access issues.

### Lessons Learned
* The importance of automating security measures using configuration management tools like Puppet.
* How to secure SSH access by disabling root login, enabling public key authentication, and using UFW to restrict access.
* Regularly monitoring and updating security settings to maintain a secure infrastructure.


### Date resolved Jun 12 20:00:00 2024