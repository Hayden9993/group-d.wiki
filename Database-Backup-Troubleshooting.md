### Getting this error when trying to run the backup_script.sh to test if the backing up is working

![image](https://github.com/Hayden9993/group-d/assets/125922692/855997a1-7e09-4b52-8ee9-c4545244b7de)

#### Changing puppet config to set user and group of file and cron job to group-d instead of root 

![image](https://github.com/Hayden9993/group-d/assets/125922692/833546af-a205-4b7b-ae98-165f3987fb5c)
  
---
  
### Getting another error when trying to run backup_script.sh to test if the backup is working
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/e386473d-f925-4917-9648-c9cac62f69c7)
  
#### Added -rp flags to command to recurse through the directory and maintain important data on modification times etc
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/7df102ce-b15b-4939-95e1-d4e2e035f763)
  
---

#### After making these fixes the backup successfully runs
    
![image](https://github.com/Hayden9993/group-d/assets/125922692/6c07309c-41c6-4f51-bbbe-3d19b3e2cb23)
