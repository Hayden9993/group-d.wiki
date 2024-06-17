### Initial Observation:

* Time Noticed: Early morning, 04-06-2024
* Manager's Message: "Please attend to your OwnCloud service asap"
* Nagios Alert: Indicated that the service was in a critical state.
* Login Page Status: The OwnCloud login page was not accessible

### Event Summary
The OwnCloud service experienced downtime due to multiple configuration and connectivity issues.

### Status
Resolved

### Impact
The downtime affected all users' ability to access the OwnCloud service, leading to significant service disruption.

### Detection
The issue was detected during regular monitoring and was confirmed by a Nagios alert and user reports.

### Root Causes

* Inactive firewall.
* Syntax error in the OwnCloud configuration file.
* Excessive database connections due to a spam bot.

### Trigger:
The immediate trigger was a combination of firewall inactivity and configuration errors.

![image (3)](https://github.com/Hayden9993/group-d/assets/64877434/54f67560-37b5-49b3-8040-713c1e9fcede)

![image (4)](https://github.com/Hayden9993/group-d/assets/64877434/33f2fac6-51cd-4fd3-85f7-f69272b6c218)

# Resolution Steps 

### Unable to access the Owncloud server
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/60005065-31c9-4041-aa0f-b882e1ac03bc)
  
_apache service went down as displayed below. Screenshot was taken around 2:05pm on Monday afternoon_
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/a898c572-f965-4123-86c1-829a73fbfcf5)
  
### Attempt at restarting Apache service was successful however the Owncloud service was still not accessible
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/c439d4f1-595d-4bc4-b8cb-428f3d95862a)
  
### After inspecting firewall it appears that it is inactive
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/1448a4dc-0fb4-4c92-a6d1-67fdf340b91f)
  
_Putting firewall back up_
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/f7627c51-4af7-44ca-a1af-c2d18dac44d3)

### After firewall came up this nagios message appeared in slack
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/a71683ed-b1ac-4d10-bde1-a97ba6da55dc)
  
### Inspecting app vm disk space yielded this message
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/5555b109-e845-4fb9-8536-1c0faacbeee3)
  
_There doesn't appear to be any issues with the disk space on the app vm so the issue must be somewhere else_

### Screenshot of our nagios page on the app-d machine 
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/76eb7196-ab55-4ced-8aac-d102583b8df1)
  
_This affirms our previous thoughts that it might not be a disk space issue as all nagios checks are failing on the app server_

  
#### Find a syntax error in this file ``` sudo vim /var/www/owncloud/config/config.php ```
```  
'dbhost' => 'db-d,
  'dbtableprefix' => 'oc_',
  'dbuser' => 'owncloud',
  'dbpassword' => 'P@ssw0rdP@ssw0rd', /// changed the password to the actual password 
```
 
#### Checking the service manualy

![image](https://github.com/Hayden9993/group-d/assets/64877434/cc71cc07-f15f-4675-9d7f-ade6fc519cff)

  
### Pinging the app server from the management server internally is successful
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/8066dace-8f04-4b4c-9e1a-66ae85a8612c)
  
_This means our other vms on the network can access the app machine just not any external connections_
  
_This is odd as our nagios page shows other machines as working fine which means that our nagios on the management is not broken_

_The issue must be between the management and the app machine, but a ping to the app machine works fine which leads me to believe there is an issue in the configuration_

### Attempting reboot
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/e8ea6078-ad2c-4c07-81c6-1f77801a292b)
  
_After restart we were locked out as I forgot to enable ssh in the ufw rules. After contacting the manager the ufw was disabled_

### Re-enabling UFW with correct rules

![image](https://github.com/Hayden9993/group-d/assets/125922692/7aace4a9-bf2d-41ee-b261-81cf411c4b46)
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/51c230b5-ba95-4ac0-b960-fafc39fdc1f6)
  
_Setting rules for OpenSSH, and port 5666 for nrpe so nagios can access commands on the app server_
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/35274b7d-21f4-4fb1-98bf-92e6a5a03de7)
  
### After restart It looks okay
  
### New issue appeared on database _Too many connections_
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/2eccaaba-1cf0-41e9-b56d-d196fab623b2)
  
#### Restarting mariadb so we can get access
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/aac19f18-4b36-4266-ae0e-26562c86c50e)
  
_After restarting the mariadb the connections are still there so there must be a bot or person somewhere spamming our db with connections_

#### Changing db ufw to only allow connections from app server so outside connections cant reach our db

![image](https://github.com/Hayden9993/group-d/assets/125922692/03cb8e06-4ad5-4e9c-a9b6-2bb4c7e3e0d2)
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/46a9bc57-0e02-4f21-af23-e6460a942f11)
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/3c21e407-3c8d-4590-87db-853bedcb0b7b)

_From viewing the ufw rules we discovered port 8140 was denied which appears to be the puppet port after a bit of research_

#### forgot to add port 5666 to db server and to allow traffic from management server for mariadb puppet check
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/1f525003-82d9-4071-bf09-5c273ab3a0c2)

![image](https://github.com/Hayden9993/group-d/assets/125922692/58171379-2cac-41af-b481-c1200c270942)
  
#### Now all nagios checks are passing
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/63e14687-125d-450a-b31a-e5ec6af862e1)

#### Allowing all local network connections on app server as it may be having issues recieving packets from the database
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/d6ec7249-af62-4d91-b99a-8fe73e70129c)

![image](https://github.com/Hayden9993/group-d/assets/125922692/3dcd4dab-ccfc-4020-9b83-e1d184c85c67)

_After a restart It still appears to be not operational_

#### Error still persist!

![image](https://github.com/Hayden9993/group-d/assets/64877434/27e27653-d683-4c14-9e8e-cc5fe6d0a3a6)

#### Found a missing speechmark in config.php file
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/eb4e0f86-a97f-4266-921a-b92b019349d8)
  
#### Syntax error 

![image](https://github.com/Hayden9993/group-d/assets/64877434/ee8b6a6d-aeec-46a8-b795-710aef32a24e)

### We have figured out that our database has lost all data
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/55881dcd-7cd6-4142-90b7-e863c1f32a34)
  
_Through this we have discovered a flaw in our backup system as it only maintains one backup and not a history of many backups as it is a dump therefore we have lost all of our data and will need to reset our database_

### Resetting database
  
_inside of mariadb_
  
```
drop database owncloud;
create database owncloud;
CREATE USER 'owncloud'@'10.2.0.6' identified by 'P@ssw0rdP@ssw0rd';
grant all privileges on *.* to 'owncloud'@'10.2.0.6' with grant option;
flush privileges;
```
  
_Outside of mariadb on db server_
  
```
sudo sed -i "/\[mysqld\]/atransaction-isolation = READ-COMMITTED\nperformance_schema = on" /etc/mysql/mariadb.conf.d/50-server.cnf
sudo /opt/puppetlabs/puppet/bin/puppet agent --test
```
  
### Attempting to setup the database for owncloud
  
```
sudo su -l www-data -s /bin/bash
cd owncloud
./occ maintenance:install \
    --database "mysql" \
    --database-name "owncloud" \
    --database-user "owncloud" \
    --database-pass "P@ssw0rdP@ssw0rd" \
    --data-dir "/var/www/owncloud/data" \
    --admin-user "admin" \
    --admin-pass "P@ssw0rdP@ssw0rd"
```
  
This returns this error
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/4c6a3fb2-502d-4a3c-9977-ccef614ad77e)
  
_Clearly the issue is that the tables don't exist inside the database, however, these commands should create these tables inside of the database_
  


_This issue has been resolved by the manager and now we are able login to Owncloud and service is back up_

![image](https://github.com/Hayden9993/group-d/assets/64877434/68beb622-e047-41d4-8ff9-0e62187bb4b1)

### Tools and Systems Used:

* Nagios: For monitoring service status.
* Bash Scripting: To identify and correct configuration issues.
* Linux Commands: du, grep, rm, kill, ps, ping.
* UFW: For managing firewall rules.
* MariaDB: For database management.

### Correspondence with Affected Parties:

* Communicated with the manager via Teams and Slack.
* Updated the status in the project documentation.

### Timeline:

* June 3, 2024, 2:05 PM: Issue discovered during monitoring and did troubleshooting. 
* June 4, 2024, 9:05 AM: Manager's notification received.
* June 4, 2024, 10:00 AM: Configuration errors corrected.
* June 4, 2024, 12:00 PM: Firewall and database issues resolved.
* June 4, 2024, 12:12 AM: Service fully restored.

### Lessons Learned:

* Regular firewall status checks are necessary.
* Configuration files should be regularly reviewed for errors.
* Implement measures to prevent excessive database connections.

### Action Items:

* Implement regular firewall and configuration reviews.
* Enhance monitoring to detect and prevent excessive database connections.
* Ensure detailed documentation and communication channels are maintained.


### Date Resolved
June 5, 2024


