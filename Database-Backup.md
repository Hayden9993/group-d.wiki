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

### Modifying the backup_script file in the backup module on mgmt machine
  
Added the following line
  
```
ssh group-d@10.2.0.7 "mysqldump -u backup -pP@ssw0rdP@ssw0rd --all-databases --add-drop-table | ssh group-d@10.2.0.5 'cat > db/db-backup.sql'"
```
  
Modified the existing code to run from backup server
  
```
ssh group-d@10.2.0.4 "rsync -a /etc/puppetlabs/code group-d@10.2.0.5:mgmt"
```
  
Full backup_script
```
#!/bin/bash
echo "Backup Process Started"
echo "Backing up puppet scripts"
ssh group-d@10.2.0.4 "rsync -a /etc/puppetlabs/code group-d@10.2.0.5:mgmt"
echo "Finished backing up puppet scripts"
echo "Backing up database"
ssh group-d@10.2.0.7 "mysqldump -u backup -pP@ssw0rdP@ssw0rd --all-databases --add-drop-table | ssh group-d@10.2.0.5 'cat > db/db-backup.sql'"
echo "Finished backing up database"
```
