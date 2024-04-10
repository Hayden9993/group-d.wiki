## Creating nrpe module

##### changing site.pp node to include new nrpe module

```/etc/puppetlabs/code/environments/production/manifests/site.pp```

![image](https://github.com/Hayden9993/group-d/assets/125922692/e36d26b3-2e16-46b8-926f-6eec6903a469)
 
*Added nrpe module to all nodes*

#### Creating nrpe module structure

![image](https://github.com/Hayden9993/group-d/assets/125922692/30192a05-906b-49d7-ada7-bf0dfa47febd)

#### Creating manifest files

![image](https://github.com/Hayden9993/group-d/assets/125922692/468bbd86-c68d-44d5-901b-426072d07d35)

*Made a mistake in naming services.pp instead of service.pp fixing this mistake below*
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/231f9464-e30d-417b-8e0a-9d3f2864a144)
 
##### setting up init.pp
 
![image](https://github.com/Hayden9993/group-d/assets/125922692/6e6e85c7-a2d0-49e1-bad8-34a6b38094ce)
 
## Configuring nrpe module