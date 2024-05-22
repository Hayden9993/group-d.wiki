### Creating mariadb-dump backup script 
```
#!/bin/bash

mariadb-dump -h 10.2.0.7 -u -p --all-databases --add-drop-table > db-backup.sql
```