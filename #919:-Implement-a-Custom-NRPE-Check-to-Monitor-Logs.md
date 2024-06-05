## DB Server 
### Custom NRPE Check Script 
``` sudo vim /usr/lib/nagios/plugins/check_logfile.sh ```

```
#!/bin/bash

LOGFILE="/var/log/syslog"
PATTERNS=("ERROR" "CRITICAL" "WARNING")
RESULT=""

for PATTERN in "${PATTERNS[@]}"; do
    if grep -q "$PATTERN" "$LOGFILE"; then
        RESULT+="$PATTERN found. "
    fi
done

if [ -z "$RESULT" ]; then
    echo "OK: No patterns found."
    exit 0
else
    echo "CRITICAL: $RESULT"
    exit 2
fi
```

#### Made the script executable ```chmod +x /usr/lib/nagios/plugins/check_logfile.sh ```

### NRPE Configuration 

#### Edited the NRPE configuration file 

```/etc/nagios/nrpe.cfg ```

##### Added this check command with all the other check comands inside DB in the nrpe.cfg file 
``` 
command[check_logfile]=/usr/lib/nagios/plugins/check_logfile.sh
```

```


















![image](https://github.com/Hayden9993/group-d/assets/64877434/f0dd7bc9-a79b-4cf0-9d8b-3a8b497ddd8c)