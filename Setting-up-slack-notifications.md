## Making new slack_notif module

#### Creating file structure
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/6b62e264-cd30-4c7e-8d20-b055d6612c8e)

### Creating Manifests files
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/b160bed5-668b-4d55-89fb-165e8f0fc2ad)
 
### manifest files config

#### init.pp
 
```
class slack_notif{
  include slack_notiff::install, slack_notif::service, slack_notif::config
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
 
#### service.pp
 
```
```
 
#### config.pp
  
```
```

### Setting up slack nagios plugin file 

#### Downloaded file from ```https://raw.github.com/tinyspeck/services-examples/master/nagios.pl```

#### Modifying file 

![image](https://github.com/Hayden9993/group-d/assets/125922692/1f5aef00-dcd9-4618-a8f2-e04dc7f920ed)

domain and token obtained from manager
 
#### Moving file to ```/etc/puppetlabs/code/modules/slack_notif/files```
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/c04fa24d-8487-4d7a-89de-45ad6e5a5808)
 

 
