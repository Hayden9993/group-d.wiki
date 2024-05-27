### Puppet module restoration
  
_Run on backup server_
  
```
rsync -a ~/mgmt/code group-d@10.2.0.4:/etc/puppetlabs
```

### database restoration
  
_Run on backup server_
  
```
#!/bin/bash

echo "Starting db restoration process" > restorelog.txt
scp -p ~/db/db-backup.sql 10.2.0.7:~
if [ $? -eq 0 ]; then
    echo "Copied db-backup to db server from backup server" >> restorelog.txt
    echo "Starting Restoration" >> restorelog.txt
    echo "Skip to bottom to ignore sql data" >> restorelog.txt
    echo -e "\n\n\n" >> restorelog.txt
    ssh 10.2.0.7 "mysql -vu backup -pP@ssw0rdP@ssw0rd < db-backup.sql" >> restorelog.txt
    echo -e "\n\n\n" >> restorelog.txt
    if [ $? -eq 0 ]; then
        echo "Restoration complete!" >> restorelog.txt
        ssh 10.2.0.7 "rm db-backup.sql"
        if [ $? -eq 0 ]; then
            echo "Backup dump cleaned from db server" >> restorelog.txt
        else
            echo "Failed to clean backup dump from db server" >> restorelog.txt
        fi
    else
        echo "Something went wrong while restoring backup on db server" >> restorelog.txt
    fi
else
    echo "Something went wrong while copying dump to 10.2.0.7" >> restorelog.txt
fi
```
 
#### This creates a file at the pwd called restorelog.txt 
  
_Use shift+g to skip to bottom of file in vim and gg to jump to top_
  