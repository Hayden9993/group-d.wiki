# Create Hosts 

## Config.pp File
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
    nagios_host { "db-d":
        target => "/etc/nagios3/conf.d/ppt_hosts.cfg",
        alias => "db",
        check_period => "24x7",
        max_check_attempts => 3,
        check_command => "check-host-alive",
        notification_interval => 30,
        notification_period => "24x7",
        notification_options => "d,u,r",
        mode => "0444",
    }
    nagios_host { "app-d":
        target => "/etc/nagios3/conf.d/ppt_hosts.cfg",
        alias => "app-d",
        check_period => "24x7",
        max_check_attempts => 3,
        check_command => "check-host-alive",
        notification_interval => 30,
        notification_period => "24x7",
        notification_options => "d,u,r",
        mode => "0444",
    }
    nagios_host { "backup-d":
    target                => "/etc/nagios3/conf.d/ppt_hosts.cfg",
    alias                 => "backup-d",
    check_period          => "24x7",
    max_check_attempts    => 3,
    check_command         => "check-host-alive",
    notification_interval => 30,
    notification_period   => "24x7",
    notification_options  => "d,u,r",
    mode                  => "0444",
 }
   nagios_host { "mgmt-d":
    target                => "/etc/nagios3/conf.d/ppt_hosts.cfg",
    alias                 => "mgmt-d",
    check_period          => "24x7",
    max_check_attempts    => 3,
    check_command         => "check-host-alive",
    notification_interval => 30,
    notification_period   => "24x7",
    notification_options  => "d,u,r",
    mode                  => "0444",
 }
}
```
1. Restart nagios3 and test using sudo /opt/puppetlabs/puppet/bin/puppet agent --test

2. Check nagios using http://20.37.209.12/nagios3 and the servers should be up now. 

![image](https://github.com/Hayden9993/group-d/assets/64877434/b0cb46ba-1b87-47b4-89d0-da5967721b27)


# Hosts groups
```
  # Creating Nagios host groups

    nagios_hostgroup { "groupd-ssh-servers":
        target => "/etc/nagios3/conf.d/ppt_hostgroups.cfg",
        mode => "0444",
        alias => "ssh servers",
        members => "db-d, backup-d, app-d, mgmt-d",
    }
    nagios_hostgroup { "db-servers":
         target => "/etc/nagios3/conf.d/ppt_hostgroups.cfg",
        mode => "0444",
        alias => "db servers",
        members => "db-d",
    }
}
```

![image](https://github.com/Hayden9993/group-d/assets/64877434/16e2bf4f-4fe1-4183-9a5f-c28f345fa865)


# Services 
```

        # Creating Nagios services

    nagios_service {"ssh":
        service_description => "ssh service",
        hostgroup_name => "groupd-ssh-servers",
        target => "/etc/nagios3/conf.d/ppt_services.cfg",
        check_command => "check_ssh",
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

    nagios_service {"mariaDB":
        service_description => "mariaDB servers",
        hostgroup_name => "db-servers",
        target => "/etc/nagios3/conf.d/ppt_services.cfg",
        check_command => "check_mysql",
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

3. Restart nagios3 and test the server

![image](https://github.com/Hayden9993/group-d/assets/64877434/60510a55-24b4-4cb0-bb46-2a237d386fbe)
 