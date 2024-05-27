## Setting Up Bacula Using a Puppet Module

### Installing bacula (Puppet master)
```
sudo apt-get install bacula-server bacula-client
```

### Created modules for bacula

![image](https://github.com/Hayden9993/group-d/assets/64877434/d81d998e-befb-41b7-9178-d10353361e78)

### In  /etc/puppetlabs/code/modules/bacula/manifests/init.pp

```
class bacula {
    package { 'bacula':
        ensure => installed,
    }

    service { 'bacula':
        ensure     => running,
        enable     => true,
        subscribe  => File['/etc/bacula/bacula-dir.conf'],
    }

    file { '/etc/bacula/bacula-dir.conf':
        ensure  => file,
        source  => 'puppet:///modules/bacula/bacula-dir.conf',
        require => Package['bacula'],
    }
}
```

* Add /etc/puppetlabs/code/modules/bacula/files/bacula-dir.conf

* Add /etc/puppetlabs/code/modules/bacula/files/bacula-sd.conf

* Add /etc/puppetlabs/code/modules/bacula/files/bacula-fd.conf


### Edit site.pp file to include the Bacula module ``` /etc/puppetlabs/code/environments/production/manifests```

```

node 'mgmt-d.foo.org.nz' {
include slack_notif
include nagios
package { 'vim' : ensure => present }
include sudo
include ntp_service
include nrpe
include bacula
}
```

* Test puppet agent using the test command ``` sudo /opt/puppetlabs/puppet/bin/puppet agent --test ```

## Using Bacula to Back Up Enterprise-Wide Data Across Linux Fleet

### Install Bacula on the agents 
```
sudo apt-get install bacula-server bacula-client
```

### In bacula-dir.conf
```
Director {                            # define myself
  Name = my-dir
  DIRport = 9101                # where we listen for UA connections
  QueryFile = "/etc/bacula/scripts/query.sql"
  WorkingDirectory = "/var/lib/bacula"
  PidDirectory = "/var/run"
  Maximum Concurrent Jobs = 1
  Password = "director_password"         # Console password
  Messages = Daemon
}

Job {
  Name = "BackupClient1"
  JobDefs = "DefaultJob"
  FileSet="Full Set"
  Schedule = "WeeklyCycle"
  Storage = my-sd
  Messages = Standard
  Pool = Default
  Client = my-fd
}

```

### In bacula-sd.conf
```
Storage {
  Name = my-sd
  SDport = 9103                # Director's port
  WorkingDirectory = "/var/lib/bacula"
  Pid Directory = "/var/run"
  Maximum Concurrent Jobs = 20
  SDAddress = 127.0.0.1
}
```

### In bacula-fd.conf
```
FileDaemon {                            # this is me
  Name = my-fd
  FDport = 9102                  # where we listen for the director
  WorkingDirectory = "/var/lib/bacula"
  Pid Directory = "/var/run"
}
```

### Restart Bacula services on all nodes
```
sudo systemctl restart bacula-dir bacula-sd bacula-fd
```


## Features of Bacula Compared to Rsync

* Centralized Management: Bacula offers a centralized management interface for scheduling and monitoring backups across all clients, whereas Rsync is more suited for individual file synchronization.

* Database Support: Bacula integrates with databases (MySQL, PostgreSQL) for tracking backups and metadata, while Rsync does not have built-in database support.

* Backup Types: Bacula supports full, differential, and incremental backups. Rsync primarily handles file synchronization and does not natively support different backup types.

* Scheduling and Automation: Bacula has built-in scheduling and automation capabilities, allowing for complex backup schedules and automated recovery testing. Rsync requires external scripting or cron jobs for scheduling.

* Storage Management: Bacula can manage various storage devices (disk, tape, cloud), while Rsync is limited to file system-level operations.

* Compression and Encryption: Bacula provides built-in compression and encryption options. Rsync supports these features but typically requires additional configuration.

