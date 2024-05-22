## On db-d machine

### Updating and installing mysql client

![image](https://github.com/Hayden9993/group-d/assets/64877434/4ddd8ef1-c1d0-44c7-9d76-54eab3518c13)

### Creating database user and applying privleges

![image](https://github.com/Hayden9993/group-d/assets/125922692/165e37df-44c3-491d-bcd4-0cba04fb57f3)

### Adding app-d to hosts on db server
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/1085b5fa-b84f-41f5-8df1-9d2275c930c5)

## On app-d machine

### Adding db-d to hosts on app server
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/05ca9e7b-0643-4217-8583-ea8076a7fc09)
  
### Connect to server from app server with:
```
sudo mysql -u owncloud -h db-d -p
```
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/03c7dcb6-32b8-43c2-906f-bcda21166cf8)

## Installing php and prerequisite packages on app-d

### adding custom php apt repository
```
sudo add-apt-repository ppa:ondrej/php
sudo apt update
```

### Install php and all dependent packages
```
sudo apt install php7.4 libapache2-mod-php7.4 php7.4-common php7.4-mbstring php7.4-xmlrpc php7.4-soap php7.4-apcu php7.4-smbclient php7.4-ldap php7.4-redis php7.4-gd
php7.4-xml php7.4-intl php7.4-json php7.4-imagick php7.4-
zip php7.4-mysql php7.4-curl
```

### Confirming after install that php7.4 is default

![image](https://github.com/Hayden9993/group-d/assets/125922692/2d3a92c7-47fc-4870-960d-96382c8d19a1)

## Configuring Apache Firewall

### install apache2
```
sudo apt install apache2
```

### adjusting firewall to allow web traffic
```
sudo ufw allow "Apache Full"
```

![image](https://github.com/Hayden9993/group-d/assets/125922692/8959bdea-23c2-41ac-987d-b89cf41e76b6)
  
_Restart apache service after changing ```sudo systemctl restart apache2```_

### Adding ownCloud server package to host repository in app-d
```
echo 'deb https://download.opensuse.org/repositories/isv:/ownCloud:/server:/10.14.0/Ubuntu_20.04/ /' | sudo tee /etc/apt/sources.list.d/isv:ownCloud:server:10.14.0.list

sudo curl -fsSL https://download.opensuse.org/repositories/isv:ownCloud:server:10.14.0/Ubuntu_20.04/Release.key | gpg --dearmor 
| sudo tee /etc/apt/trusted.gpg.d/isv_ownCloud_server_10.14.0.gpg >/dev/null
```
```
sudo apt update
sudo apt install owncloud-complete-files
```

### Creating puppet module for owncloud in management server
```
sudo mkdir /etc/puppetlabs/code/modules/owncloud
cd /etc/puppetlabs/code/modules/owncloud
sudo mkdir /etc/puppetlabs/code/modules/owncloud/manifests
```
#### creating manifests files
```
sudo touch /etc/puppetlabs/code/modules/owncloud/manifests/init.pp
sudo touch /etc/puppetlabs/code/modules/owncloud/manifests/install.pp
sudo touch /etc/puppetlabs/code/modules/owncloud/manifests/dbconfig.pp
sudo touch /etc/puppetlabs/code/modules/owncloud/manifests/apache.pp
```
* inside init.pp file
```

class owncloud {
  include owncloud::install,owncloud::apache,owncloud::dbconfig
}
```

* inside install.pp file 
```
class owncloud::install {

  # Install Owncloud package(s)
  package { 'owncloud-complete-files' :
    ensure => present,
  }

}
```


* adding owncloud in site.pp file 

![image](https://github.com/Hayden9993/group-d/assets/64877434/c32ad3f5-5b45-4b6a-bc7a-e028c2b52e37)

* apply and test app server

![image](https://github.com/Hayden9993/group-d/assets/64877434/aee06a02-95f1-4a94-91d6-c70bc07bf07f)

* inside apache.pp file
```

class owncloud::apache {

  # Define virtual host for Owncloud
  file { 'owncloud.conf':
    path   => '/etc/apache2/sites-available/owncloud.conf',
    ensure => present,
    owner  => 'root',
    group  => 'root',
    mode   => '0644',
    content => "
<VirtualHost *:80>
ServerName app-d
DirectoryIndex index.php index.html
DocumentRoot /var/www/owncloud
<Directory /var/www/owncloud>
  Options +FollowSymlinks -Indexes
  AllowOverride All
  Require all granted

  <IfModule mod_dav.c>
    Dav off
  </IfModule>

  SetEnv HOME /var/www/owncloud
  SetEnv HTTP_HOME /var/www/owncloud
</Directory>
</VirtualHost>
",
  }

 # Add sed command to replace html with owncloud in 000-default.conf
  exec { 'replace_html_with_owncloud':
    command     => "sudo sed -i 's#html#owncloud#' /etc/apache2/sites-available/000-default.conf",
    path        => '/usr/bin:/usr/sbin:/bin',
    refreshonly => true,
  }

  # Enable owncloud site
  exec { 'enable_owncloud_site':
    command     => 'sudo a2ensite owncloud',
    path        => '/usr/bin:/usr/sbin:/bin',
    refreshonly => true,
    notify      => Exec['restart_apache_service'],
  }

  # Restart Apache service when necessary
  exec { 'restart_apache_service':
    command     => 'sudo systemctl restart apache2',
    path        => '/usr/bin:/usr/sbin:/bin',
    refreshonly => true,
  }


}
```
* inside dbconfig.pp file
```
class owncloud::dbconfig {
 
  # Ensure transaction-isolation level is set and performance_schema is on
  exec { 'configure_mysql_settings':
    command     => "sudo sed -i '/\\[mysqld\\]/atransaction-isolation = READ-COMMITTED\\nperformance_schema = on' /etc/mysql/mariadb.conf.d/50-server.cnf",
    path        => '/usr/bin:/usr/sbin:/bin',
    refreshonly => true,
    notify      => Exec['restart_mysql_service'],
  }
 
  # Start MariaDB service
  exec { 'start_mysql_service':
    command     => 'sudo systemctl start mariadb',
    path        => '/usr/bin:/usr/sbin:/bin',
    refreshonly => true,
    notify      => Exec['configure_owncloud_database'],
  }
 
# config using the db-d host name
exec { 'configure_owncloud_database':
  command     => "mysql -u root -e \"CREATE DATABASE IF NOT EXISTS owncloud; \
                  CREATE USER IF NOT EXISTS 'owncloud'@'db-d' IDENTIFIED BY 'password_here'; \
                  GRANT ALL PRIVILEGES ON owncloud.* TO 'owncloud'@'db-d' WITH GRANT OPTION; \
                  FLUSH PRIVILEGES;\"",
  path        => '/usr/bin:/usr/sbin:/bin',
  refreshonly => true,
}
 
 
  # Restart MariaDB service when necessary
  exec { 'restart_mysql_service':
    command     => 'sudo systemctl restart mariadb',
    path        => '/usr/bin:/usr/sbin:/bin',
    refreshonly => true,
  }
 
}
```

* test app server ``` sudo /opt/puppetlabs/puppet/bin/puppet agent --test``` and restart apache2 ```sudo systemctl restart apache2```
#### got error while trying logging in 
issue - https://github.com/Hayden9993/group-d/wiki/Issues-while-setting-up-owncloud

* after some troubleshooting got it working 

* Connect using public ip address of app server 

![image](https://github.com/Hayden9993/group-d/assets/64877434/62edf6e5-4a33-4a74-a25b-369daefcb3c4)

* Created and account on owncloud and succefully in!

![image](https://github.com/Hayden9993/group-d/assets/64877434/012cff98-0ba6-45bf-a024-6a6c6323b2ff)
