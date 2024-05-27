### Puppet module restoration
  
_Run on backup server_
  
```
rsync -a ~/mgmt/code group-d@10.2.0.4:/etc/puppetlabs
```

### database restoration
  
_Run on backup server_
  
```
#!/bin/bash

echo "Starting db restoration process" >> backuplog.txt
scp -p ~/db/db-backup.sql 10.2.0.7:~
echo "Copied db-backup to db server from backup server" >> backuplog.txt
echo "Starting Restoration" >> backuplog.txt
ssh 10.2.0.7 "mysql -vu backup -pP@ssw0rdP@ssw0rd < db-backup.sql" >> backuplog.txt
echo "Restoration complete!" >> backuplog.txt
ssh 10.2.0.7 "rm db-backup.sql"
echo "Backup dump cleaned from db server" >> backuplog.txt
```