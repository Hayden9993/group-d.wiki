### On the app vm, error while connecting to the Mariadb server

 ![image](https://github.com/Hayden9993/group-d/assets/64877434/e29c35be-86ae-48a0-a04a-ba68ec63c187)

### Expected Solution!

#### The name of the app vm is wrong in the database

![image](https://github.com/Hayden9993/group-d/assets/64877434/759e371c-0a72-4134-96f5-480ddcbf9273)

### Still not working 

![image](https://github.com/Hayden9993/group-d/assets/64877434/4e304468-8dcb-4414-8587-466e4081a259)


### got the default page when try logging in 

![image](https://github.com/Hayden9993/group-d/assets/64877434/820ee25b-2a1d-401c-88d2-252989105b29)

### solution!

* Enable the ownCloud Site
```
sudo a2ensite owncloud.conf
```

* Disable the Default Site
```
sudo a2dissite 000-default.conf
```
* Restart apache2 again
```
sudo systemctl restart apache2
```

### got error while creating account

![image](https://github.com/Hayden9993/group-d/assets/64877434/115626a1-a543-47eb-89b1-4e0b2e7f8c42)

# Solution!
Solved by changing the mariadb host to 10.0.2.6 from app-d and we successfully create an account and able to login



