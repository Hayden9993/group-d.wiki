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

* Made the script executable ```chmod +x /usr/lib/nagios/plugins/check_logfile.sh ```

## Mgmt Server
### NRPE Configuration 

* Edited the NRPE configuration file ```/etc/puppetlabs/code/modules/nrpe/files/nrpe.cfg ```

``` sudo systemctl restart nagios-nrpe-server ```

##### Added this check command with all the other check comands inside DB in the nrpe.cfg file 
``` 
command[check_logfile]=/usr/lib/nagios/plugins/check_logfile.sh
```

### Nagios Configuration 

#### Inside existing config.pp file
```
nagios_hostgroup {"Check-Logfiles":
  target => "/etc/nagios3/conf.d/ppt_hostgroups.cfg",
  mode => "0444",
  alias => "Check logfiles",
  members => "db-d",
}


nagios_service { "db_logfiles_check":
  service_description => "Checking DB Logfiles",
  hostgroup_name => "Check-Logfiles",
  target => "/etc/nagios3/conf.d/ppt_services.cfg",
  check_command => "check_nrpe!check_logfile",
  max_check_attempts => 3,
  retry_check_interval => 1,
  normal_check_interval => 5,
  check_period => "24x7",
  notification_interval => 30,
  notification_period => "24x7",
  notification_options => "w,u,c",
  contact_groups => "slackgroup",
  mode => "0444",
}
```

* Test puppet agent ```  sudo /opt/puppetlabs/puppet/bin/puppet agent --test ```
* Restart nagios3


### Can now view the service on Nagios

![image](https://github.com/Hayden9993/group-d/assets/64877434/f0dd7bc9-a79b-4cf0-9d8b-3a8b497ddd8c)


### Tools and Systems Used
* Bash scripting
* NRPE
* Nagios
* Puppet

### Challenges Faced
* Writing a reliable script to monitor log files for specific patterns.
* Configuring NRPE and Nagios to properly execute and display the check results.

### Lessons Learned
* The importance of monitoring log files for critical patterns to detect issues early.
* How to use NRPE and Nagios for remote system monitoring.

### Date resolved  Jun 05 13:28:55 2024
