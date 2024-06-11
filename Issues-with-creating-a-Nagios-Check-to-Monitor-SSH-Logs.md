### Current errors while testing 

![image](https://github.com/Hayden9993/group-d/assets/64877434/1e6b4e98-41ac-412c-b1e7-11b55b844953)


![image](https://github.com/Hayden9993/group-d/assets/64877434/d826eaeb-41f8-40c0-954c-660ce273659b)


![image](https://github.com/Hayden9993/group-d/assets/64877434/c23473ec-e43d-4943-b159-09facc1670e5)

![image](https://github.com/Hayden9993/group-d/assets/64877434/ec100b36-29a1-4125-a59c-c5ee12efab3e)

### Possible Solutions!

#### Regenerate and Clean certificates

#### helpful link: ``` https://github.com/Hayden9993/group-d/wiki/Puppet-setup```

## SOLUTION!
#### No permissions on puppet 

![image (2)](https://github.com/Hayden9993/group-d/assets/64877434/d058ebeb-5882-4017-bb37-0781fec4664b)

#### Set permissions again

![image (3)](https://github.com/Hayden9993/group-d/assets/64877434/5e75314b-a241-40fd-b156-580fd763b454)

#### The puppetserver running again 
![image (4)](https://github.com/Hayden9993/group-d/assets/64877434/6803b723-b0ef-451a-a721-7d0e97de47ec)

#### Run a test again  

![image](https://github.com/Hayden9993/group-d/assets/64877434/d4718583-29e3-45e8-9c3f-fda7c4dcb2a3)

#### ```UNKOWN``` error at this stage

![image (5)](https://github.com/Hayden9993/group-d/assets/64877434/c4a99f4f-f34e-431f-b059-82016d851bad)


#### Run a test on db again which generates a certificate 

![image](https://github.com/Hayden9993/group-d/assets/64877434/81ef1c9c-8366-4fab-b14a-d63e2da68ff7)


#### Signed it on mgmt-d 

![image](https://github.com/Hayden9993/group-d/assets/64877434/a19570c6-1168-4643-b52b-61d5f31e0396)

##### Run a test again which brings the service up and run checks 

![image](https://github.com/Hayden9993/group-d/assets/64877434/58c98a3e-f795-439c-9101-a52b19c26453)

#### Similarly for backup and app 

![image](https://github.com/Hayden9993/group-d/assets/64877434/dea61faf-464b-452a-bd70-cc8ba7429a77)

![image](https://github.com/Hayden9993/group-d/assets/64877434/3c235682-a354-416a-b05a-fcd80be328d7)

#### Signed the requested certificates on mgmt-d

![image](https://github.com/Hayden9993/group-d/assets/64877434/6996777e-015e-412f-8b47-ad55eaeee4e9)

* Restart nagios3 ``` sudo systemctl restart nagios3```

### Can now see the Checks on Nagios

![image](https://github.com/Hayden9993/group-d/assets/64877434/64a408c5-ec45-48e1-9b31-b7bac714cad3)


