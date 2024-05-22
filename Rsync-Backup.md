### Created a account username corresponding to the team’s letter which is group-d and added user to the sudo group  

* Successfull login using new credentials

![image](https://github.com/Hayden9993/group-d/assets/64877434/7fbbe8c2-c93a-4762-88d1-7f405f6cf769)

### Arrange home directory with sub-directories

![image](https://github.com/Hayden9993/group-d/assets/64877434/b40f4932-c23d-4802-93bd-a704db0e3d19)

### Generate ssh keys on all vms

```
ssh_keygen
```

### copy ssh public key to remote backup server

```
cat id_rsa.pub | ssh group-d@20.211.153.89 'cat >> ~/.ssh/authorized_keys'
```

### Create Backup script

```
#!/bin/bash
echo "Backup Process Started"
echo "Backing up to remote server"
rsync -a /etc/puppetlabs/code group-d@20.211.153.89:mgmt
echo "Backing up to local server"
rsync -a /etc/puppetlabs/code group-d@10.2.0.5:mgmt
echo "Backup Process Finished"
~

```

### Make puppet Module for distributing script

##### Creating Module File structure
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/caca8b0b-0186-4ec8-9138-c9465b146321)
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/1f70df14-6582-48bc-968a-0c4183189bd9)
  
##### Moving script into files directory
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/53190c35-2f28-45ff-94c8-6db341e05bd6)
  
#### Creating Manifests

##### init.pp

```
class backup {
  include backup::install, backup::config
}
```

##### install.pp

```
class backup::install {
  package{ "rsync":
    ensure=>present,
  }
}
```

##### config.pp

```
class backup::config{
  file { "/home/group-d/backup_script.sh":
    ensure => present,
    source => "puppet:///modules/backup/backup_script.sh",
    mode => "0774",
    owner => "root",
    group => "root",
  }

  cron { "backup_script":
    command => "/home/group-d/backup_script.sh",
    user => "root",
    hour => "*/6",
    minute => 0,
    require => Class[backup::install],
  }
}
```

### Add backup module to mgmt node in site.pp file
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/9a3c3638-edf4-45b3-880c-d668978eaf6f)
  
### View crontab to check if the configuration was successful

![image](https://github.com/Hayden9993/group-d/assets/125922692/cd6f18f4-dedb-485d-9f2b-51bc3095a5c5)
