## Creating nrpe module

##### changing site.pp node to include new nrpe module

```/etc/puppetlabs/code/environments/production/manifests/site.pp```

![image](https://github.com/Hayden9993/group-d/assets/125922692/e36d26b3-2e16-46b8-926f-6eec6903a469)
 
*Added nrpe module to all nodes*

#### Creating nrpe module structure

![image](https://github.com/Hayden9993/group-d/assets/125922692/30192a05-906b-49d7-ada7-bf0dfa47febd)

#### Creating manifest files

![image](https://github.com/Hayden9993/group-d/assets/125922692/468bbd86-c68d-44d5-901b-426072d07d35)

##### setting up init.pp
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/6e6e85c7-a2d0-49e1-bad8-34a6b38094ce)
 
## Install NRPE server using install.pp
```
class nrpe::install {
        package{"nagios-nrpe-server":
        ensure=>present,
        }
}

````

![image](https://github.com/Hayden9993/group-d/assets/64877434/b49657fa-55ac-40f3-b2d7-562e13a07d4d)


## Create service.pp to check if NRPE is running
