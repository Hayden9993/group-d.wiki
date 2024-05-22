### Creating a backup user on the database accessible locally
```
GRANT ALL ON *.* to 'backup'@'localhost' IDENTIFIED BY 'P@ssw0rdP@ssw0rd';
FLUSH PRIVILEGES;
```

### putting db-d sshkey into authorized keys on backup-d
```
cat id_rsa.pub | ssh group-d@10.2.0.5 'cat >> ~/.ssh/authorized_keys'
```

### setting db-d ssh password authentication to no

![image](https://github.com/Hayden9993/group-d/assets/125922692/37362744-0130-409e-86d7-b130f9589762)

### Creating mariadb-dump backup script 
```
#!/bin/bash

mysqldump -u backup -pP@ssw0rdP@ssw0rd --all-databases --add-drop-table | ssh group-d@10.2.0.5 "cat > db-backup.sql"
```
