### creating a backup user on the database with remote access from backup server
```
GRANT ALL ON *.* to 'backup'@'10.2.0.5' IDENTIFIED BY 'P@ssw0rdP@ssw0rd';
FLUSH PRIVILEGES;
```

### Creating mariadb-dump backup script 
```
#!/bin/bash

mariadb-dump -h 10.2.0.7 -u backup -p P@ssw0rdP@ssw0rd --all-databases --add-drop-table > db-backup.sql
```