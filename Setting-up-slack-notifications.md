## Making new slack_notif module

#### Creating file structure
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/6b62e264-cd30-4c7e-8d20-b055d6612c8e)
 
### manifest files config

#### init.pp
 
```
class slack_notif{
  include slack_notif::install, slack_notif::config
}
```
 
#### install.pp
 
```
class slack_notif::install {
  package{"libwww-perl":
    ensure=>present,
  }
  package{"libcrypt-ssleay-perl":
    ensure =>present,
  }
}
```
 
#### config.pp
  
```
class slack_notif::config {

file{ "/usr/lib/nagios/plugins/nagios.pl":
    ensure => present,
    source => "puppet:///modules/slack_notif/nagios.pl",
    mode    => "0755",
    owner =>  "nagios",
    group =>  "nagios",
    require => Class["slack_notif::install"],
 }


file{ "/etc/nagios-plugins/config/slack.cfg":
    ensure => present,
    source => "puppet:///modules/slack_notif/slack.cfg",
    mode    => "0755",
    owner =>  "nagios",
    group =>  "nagios",
    require => Class["slack_notif::install"],
  }
}

```

### Setting up slack nagios plugin file 

#### Downloaded file from ```https://raw.github.com/tinyspeck/services-examples/master/nagios.pl```

#### Modifying file 

![image](https://github.com/Hayden9993/group-d/assets/125922692/1f5aef00-dcd9-4618-a8f2-e04dc7f920ed)

domain and token obtained from slack
 
#### Moving file to ```/etc/puppetlabs/code/modules/slack_notif/files```
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/c04fa24d-8487-4d7a-89de-45ad6e5a5808)

### Setting up slack.cfg file

#### creating file in the files directory of the slack_notif module
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/49ee69b8-71c6-400e-9a07-8d3e4edd4eee)
 
#### Configuring the slack.cfg file
 
```
define command {
  command_name notify-service-by-slack
  command_line /usr/lib/nagios/plugins/nagios.pl -field slack_channel=group-d -field \
  HOSTALIAS="$HOSTNAME$" -field SERVICEDESC="$SERVICEDESC$" \
    -field SERVICESTATE="$SERVICESTATE$" -field SERVICEOUTPUT="$SERVICEOUTPUT$" \
    -field NOTIFICATIONTYPE="$NOTIFICATIONTYPE$"
}

define command {
  command_name notify-host-by-slack
  command_line /usr/lib/nagios/plugins/nagios.pl -field slack_channel=group-d -field \
  HOSTALIAS="$HOSTNAME$" -field HOSTSTATE="$HOSTSTATE$" \
    -field HOSTOUTPUT="$HOSTOUTPUT$" \
    -field NOTIFICATIONTYPE="$NOTIFICATIONTYPE$"
}
```

## Add configuration to config.pp in the **nagios** module
 
```
# Nagios Contacts for slack notifications

    nagios_contact { "slack":
        target => "/etc/nagios3/conf.d/ppt_contacts.cfg",
        alias => "Slack",
        mode    => "0755",
        service_notification_period => "24x7",
        host_notification_period => "24x7",
        service_notification_options => "w,u,c,r",
        host_notification_options => "d,r",
        service_notification_commands => "notify-service-by-slack",
        host_notification_commands => "notify-host-by-slack",
        email => "root@localhost",
    }
}
``` 
 
```
# Nagios Contract groups

    nagios_contactgroup { "slackgroup":
        target => "/etc/nagios3/conf.d/ppt_contactgroups.cfg",
        alias => "Slack channel",
        mode    => "0755",
        members => "slack",
    }
```

## Add contact_groups => "slackgroup" to each nagios host in the config.pp file  

![image](https://github.com/Hayden9993/group-d/assets/64877434/9fd84f27-f037-4fb5-ae17-f1263a50c24b)

## If wanting each service notified , we can add the same thing to the nagios_service 
### Change admins to contact_groups        => 'slackgroup'
```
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
        contact_groups => "slackgroup",
        mode => "0444",
```

## Restart nagios and test 

![image](https://github.com/Hayden9993/group-d/assets/64877434/4a268ce5-1731-4331-a62a-67cb11a5664d)


## Notifications check on slack

![image](https://github.com/Hayden9993/group-d/assets/64877434/a2d980a0-fb11-4826-864a-830e9718c244)


## One more example of notifications on my laptop 

![image](https://github.com/Hayden9993/group-d/assets/64877434/9a0365cc-8eda-4141-b682-97273d1457be)

