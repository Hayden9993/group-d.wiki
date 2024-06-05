### Downloading ubuntu server onto app server _at ```/home/group-d```_
```
wget https://releases.ubuntu.com/24.04/ubuntu-24.04-live-server-amd64.iso
```

### Creating script to make admin users and upload ubuntu iso to their storage
```
#!/bin/bash

cd /var/www/owncloud
for ((i=1;i<=3;i++));
do
  username="OwncloudAccountManager$i"
  export password=$(openssl rand -base64 12)
  echo "$username : $password" >> users.txt
  sudo -u www-data OC_PASS=$password php occ user:add \
        --password-from-env \
        --group="admin" $username
  cp /home/group-d/ubuntu-24.04-live-server-amd64.iso /var/www/owncloud/data/$username/files/ubuntu-24.04-live-server-amd64.iso
  sudo -u www-data php occ files:scan $username
done
```
  
#### applying correct permissions to the script and making it owned by root so it can access the /var/www/owncloud directory
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/2f1f27f1-486f-4da3-8a08-1cf78ae99522)
  
#### running the script

