#### Enabling SSL

```
sudo a2enmod ssl
sudo systemctl restart apache2
```

#### Creating the SSL Certificate

```
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/apache-selfsigned.key -out /etc/ssl/certs/apache-selfsigned.crt 
```
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/8bda99d9-b08a-4671-90eb-2334312af7a6)
  
_Image above shows what fields need to be when requested after entering the command_
  
### Modifying owncloud puppet module apache.pp manifest
  
##### use ssl cert and key
![image](https://github.com/Hayden9993/group-d/assets/125922692/3c7fec41-c8aa-4a62-8b64-f5e721633358)

##### Rerouting http requests to https
![image](https://github.com/Hayden9993/group-d/assets/125922692/cb56a2de-0f19-4cc2-966e-3bdde5ad6c9f)

#### New apache.pp manifest file
  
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
<VirtualHost *:443>
ServerName app-d
DirectoryIndex index.php index.html
DocumentRoot /var/www/owncloud
SSLEngine on
SSLCertificateFile /etc/ssl/certs/apache-selfsigned.crt
SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key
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

<VirtualHost *:80>
  ServerName app-d
  Redirect / https://13.75.150.245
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

### enable config file with a2ensite
  
```
sudo a2ensite owncloud.conf
sudo systemctl reload apache2
```

### Working https   

![image](https://github.com/Hayden9993/group-d/assets/125922692/182d4a4b-52c7-4800-acfe-0947e320586a)

### Tools and Systems Used
* Apache
* OpenSSL
* Puppet
* Bash scripting

### Challenges Faced
* Generating and configuring SSL certificates correctly.
* Ensuring proper redirection from HTTP to HTTPS.
* Modifying the Puppet module to incorporate the new SSL configuration.

### Lessons Learned
* The importance of SSL for secure communications.
* How to generate and configure SSL certificates using OpenSSL.
* The role of Puppet in automating system configurations and managing infrastructure.
 
### Date resolved  May 30 11:11:16 2024
