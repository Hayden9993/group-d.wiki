### Downloading ubuntu server onto app server _at ```/home/group-d```_
```
wget https://releases.ubuntu.com/24.04/ubuntu-24.04-live-server-amd64.iso
```

### Creating admin users and uploading ubuntu iso to their storage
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
        --group "admin"\ 
        $username
  cp /home/group-d/ubuntu-24.04-live-server-amd64.iso /var/www/owncloud/data/$username/files/ubuntu-24.04-live-server-amd64.iso
  sudo -u www-data php occ files:scan $username
done
```