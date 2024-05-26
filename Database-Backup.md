### Creating a backup user on the database accessible locally
```
GRANT ALL ON *.* to 'backup'@'localhost' IDENTIFIED BY 'P@ssw0rdP@ssw0rd';
FLUSH PRIVILEGES;
```

### putting db-d sshkey into authorized keys on backup-d
```
cat id_rsa.pub | ssh group-d@10.2.0.5 'cat >> ~/.ssh/authorized_keys'
```

### putting backup-d sshkey into authorized keys on db-d

```
cat id_rsa.pub | ssh group-d@10.2.0.7 'cat >> ~/.ssh/authorized_keys'
```

### setting db-d and backup-b ssh password authentication to no @ ```/etc/ssh/ssh_config```

![image](https://github.com/Hayden9993/group-d/assets/125922692/37362744-0130-409e-86d7-b130f9589762)
  
#### and @ ```/etc/ssh/sshd_config```
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/6219de2d-8fd5-48d5-afec-9129de22e28d)


### Modifying the backup_script file in the backup module on mgmt machine
  
#### Added the following line
  
```
ssh group-d@10.2.0.7 "mysqldump -u backup -pP@ssw0rdP@ssw0rd --all-databases --add-drop-table | ssh group-d@10.2.0.5 'cat > db/db-backup.sql'"
```
  
#### Modified the existing code to run from backup server and only backup to local server
  
```
ssh group-d@10.2.0.4 "rsync -a /etc/puppetlabs/code group-d@10.2.0.5:mgmt"
```

#### Backing up the local backup to the remote server
```
echo "Syncing changes to remote server"
echo "Syncing app directory"
scp -rp app group-d@20.211.153.89:app
echo "Syncing db directory"
scp -rp db group-d@20.211.153.89:db
echo "Syncing mgmt directory"
scp -rp mgmt group-d@20.211.153.89:mgmt
echo "Syncing backup directory"
scp -rp backup group-d@20.211.153.89:backup
echo "Finished Syncing Process"
```

#### Change to site.pp to include backup only on backup server
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/d1276e28-9ec0-482e-a076-58cbfe86e6e8)
    
_No longer an include backup statement under mgmt_
  
### Full changed backup_script
```
#!/bin/bash
echo "Backup Process Started"
echo "Backing up puppet scripts"
ssh group-d@10.2.0.4 "rsync -a /etc/puppetlabs/code group-d@10.2.0.5:mgmt"
echo "Finished backing up puppet scripts"
echo "Backing up database"
ssh group-d@10.2.0.7 "mysqldump -u backup -pP@ssw0rdP@ssw0rd --all-databases --add-drop-table | ssh group-d@10.2.0.5 'cat > db/db-backup.sql'"
echo "Finished backing up database"
echo "Syncing changes to remote server"
echo "Syncing app directory"
scp -rp app group-d@20.211.153.89:app
echo "Syncing db directory"
scp -rp db group-d@20.211.153.89:db
echo "Syncing mgmt directory"
scp -rp mgmt group-d@20.211.153.89:mgmt
echo "Syncing backup directory"
scp -rp backup group-d@20.211.153.89:backup
echo "Finished Syncing Process"
echo "Backup process finished"
```

### Testing backup script to ensure backup is successful
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/b4b569bf-b358-4792-9226-bbdb3b3a5af5)
  
  



