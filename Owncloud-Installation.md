## On db-d machine

### Updating and installing mysql client

![image](https://github.com/Hayden9993/group-d/assets/64877434/4ddd8ef1-c1d0-44c7-9d76-54eab3518c13)

### Creating database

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




