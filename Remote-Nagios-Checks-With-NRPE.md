## Creating nrpe module

#### changing site.pp node to include new nrpe module

```/etc/puppetlabs/code/environments/production/manifests/site.pp```

![image](https://github.com/Hayden9993/group-d/assets/125922692/e36d26b3-2e16-46b8-926f-6eec6903a469)
 
*Added nrpe module to all nodes*

### Creating nrpe module structure

![image](https://github.com/Hayden9993/group-d/assets/125922692/30192a05-906b-49d7-ada7-bf0dfa47febd)

### Creating manifest files

![image](https://github.com/Hayden9993/group-d/assets/125922692/468bbd86-c68d-44d5-901b-426072d07d35)

*For testing purposes we will want to modifying the -w and -c parameters to change the warning and critical levels*

#### setting up init.pp
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/6e6e85c7-a2d0-49e1-bad8-34a6b38094ce)
 
#### setting up install.pp
```
class nrpe::install {
        package{"nagios-nrpe-server":
        ensure=>present,
        }
}

````

#### setting up service.pp
```
class nrpe::service {
    service { "nagios-nrpe-server":
    ensure     => running,
    hasstatus  => true,
    hasrestart => true,
    enable     => true,
    require    => Class["nrpe::config"],
  }
}
```

#### setting up config.pp
```
class nrpe::config {

file{ "/etc/nagios/nrpe.cfg":
    ensure => present,
    source => "puppet:///modules/nrpe/nrpe.cfg",
    mode    => "0644",
    owner =>  "nagios",
    group =>  "nagios",
    require => Class["nrpe::install"],
    notify  => Class["nrpe::service"],
  }
}
```

### copying the nrpe config to the puppet nrpe module file
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/9359bcc9-69f5-4310-9078-3bc36b34758a)

#### modifying the file so it allows connections from our management server

![image](https://github.com/Hayden9993/group-d/assets/125922692/62986781-75ed-4684-8e7b-ba0854960260)

#### modifying the command[check_hda1] to command[check_sda1] as we dont have our root mounted to hda1 but instead to sda1

![image](https://github.com/Hayden9993/group-d/assets/125922692/bb015929-abd7-4ac0-803c-b001a5ba64dd)

*the -w and -c parametres can be changed for testing purposes to test if the command is working*
 
##  Nagios Server Configuration

### install plugins inside install.pp for the Nagios module
```
class nagios::install {
        package{ "nagios3":
        ensure=>present,
        }
        package { "apache2-utils":
                ensure => present,
        }
        package { "nagios-nrpe-plugin":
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

### config.pp from Nagios module 

**added line**
```
nagios_hostgroup{ "Remote-Disks":
        target => "/etc/nagios3/conf.d/ppt_hostgroups.cfg",
        mode => "0444",
        alias => "Remote Disks",
        members => "db-d, backup-d, app-d, mgmt-d"
}
```

### service.pp from Nagios module 
```
# new service for disk check via NRPE

    nagios_service {"root_disk_check":
        service_description => "Root Disk Space",
        hostgroup_name => "Remote-Disks",
        target => "/etc/nagios3/conf.d/ppt_services.cfg",
        check_command => "check_nrpe!check_sda1",
        max_check_attempts => 3,
        retry_check_interval => 1,
        normal_check_interval => 5,
        check_period => "24x7",
        notification_interval => 30,
        notification_period => "24x7",
        notification_options => "w,u,c",
        contact_groups => "admins",
        mode => "0444",
    }
}
```

### changing values in nrpe.cfg to warn at 98% to test if it works
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/9b323eef-7819-4786-915a-f54366ad2773)
 
*Seems to be working*
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/c14053cd-357f-4c82-803a-d9a07f863dea)
 
**Made sure to go back and change back to 20% and 10%**
