## Changes made to 50-server.cnf in MariaDB module file at ```/etc/puppetlabs/code/modules/mariadb/files/50-server.cnf```
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/731440f5-52f9-4c19-a2ee-9eb31537faf3)
 
commented out bind-address to allow remote connections to the mariadb server
 
## Creating nagios user on the mariadb database on the db-d machine
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/f58587b1-f125-4e73-ac39-14b8c80b48d1)
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/589c43fd-6a97-4091-95d2-e2ab5f4d1097)
 
## Checking user was made successfully 
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/2adfcea1-6031-4703-ba27-7ef084c1d1b9)

## Checking if mgmt-d can connect to db remotely using check_mysql manually
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/57ed93c2-50eb-4972-8192-e72bda2835f3)
 
## Modified the check_command line for the mariaDB service in nagios module config.pp in manifests
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/023c0de6-fa49-4cc2-ba62-cdf21dcb2853)


 

 
