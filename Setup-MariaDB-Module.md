## mariadb module structure 
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/8012492d-9e53-4998-8772-ab927ed171d2)
 
## installing 50-server.cnf file

```
cd ~
git clone https://github.com/OlayinkaOP/OE2.git
sudo cp /OE2/50-server.conf /etc/puppetlabs/code/modules/mariadb/files/50-server.conf
```

## mariadb install.pp

```
class mariadb::install {
        package { "mariadb-server" :
                ensure => present,
                require => User["mysql"],
        }
        user { "mysql":
                ensure => present,
                comment => "MariaDB user",
                gid => "mysql",
                shell => "/bin/false",
                require => Group["mysql"],
        }
        group { "mysql" :
                ensure => present,
        }
}
```

## mariadb config.pp
 
```
class mariadb::config {
        file { "/etc/mysql/mariadb.conf.d/50-server.cnf":
                ensure => present,
                source => "puppet:///modules/mariadb/50-server.cnf",
        mode => "0444",
        owner => "root",
        group => "root",
        require => Class["mariadb::install"],
        notify => Class["mariadb::service"],
        }
}
```
 
## mariadb service.pp
 
```
class mariadb::service {
        service { "mysql" :
                ensure => running,
                hasstatus => true,
                hasrestart => true,
                enable => true,
                require => Class["mariadb::config"],
        }
}
```
 
## mariadb init.pp
 
```
class mariadb {
        include mariadb::install, mariadb::config, mariadb::service
}
```
 
## include in production environment 
  
make sure ```include mariadb``` is inside of the site.pp file in production environment
 
```
node 'db-d.foo.org.nz' {
include mariadb
}
```

## db puppet test output example
![image](https://github.com/Hayden9993/group-d/assets/125922692/f3a41377-3972-4482-8266-9641fd363d73)

## Modification to 50-server.cnf file in mariadb/files

![image](https://github.com/Hayden9993/group-d/assets/125922692/ddb2cfba-dad4-4c8b-8a85-adf636664337)
 
This modification was made to allow remote connection to the mariadb server


