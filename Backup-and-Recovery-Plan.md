### Types of data backups

![image](https://github.com/Hayden9993/group-d/assets/64877434/6ef5cf07-db86-40ef-813c-15fbab31a43d)

  
### Things to backup
  
- Database
- Puppet Config
  
### Database Backup **On db server**
  
- full backup once a week onsite and offsite (using mariadb-dump)
- incremental backups every hour by copying the binary logs
- Info on [Mariadb backups](https://mariadb.com/kb/en/mariadb-backups-overview-for-sql-server-users/#hot-backups-mariabackup)
- Use scp to copy local backup to offsite (**scp is prefered as it uses port 22 so we dont have to open any new ports**)  

### Puppet config backup **On mgmt server**
  
- local backup to backup server every 8 hours 
- cron job running rsync command
- incremental

## Restoring Backups
  
### Database Backup

- Restore from most recent dump (execute the sql statements)
- add incremental changes by [Restoring Binary Logs](https://mariadb.com/kb/en/using-mariadb-binlog/) ```mariadb-binlog binlog-filenames | mysql -u root -p```

### Puppet config

- Since rsync isn't designed for disaster recovery we need to create a disaster recovery script that pulls all the increments and applies them to the server
- [Information on Rsync](https://www.techtarget.com/searchdatabackup/tutorial/Tutorial-Use-Linux-rsync-backup-to-protect-files)

## Potential Threats

- User Error, Issues caused by either administrators while working on a system (e.g rm -rfd /. instead of ./)
- Data corruption (e.g packets getting corrupted and delivering broken data to puppet clients, breaking their config)
- malicious database usage (sql injection attack forcing tables to be dropped)
- Outside attacker gaining access to a machine requiring us to reset the machine and patch the vunerability