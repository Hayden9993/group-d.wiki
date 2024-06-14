### Created script for SSH failed logins on all 4 servers
```
sudo vim /usr/lib/nagios/plugins/check_ssh_logins.sh
```

```
#!/bin/bash

# Define variables
LOG_FILE="/var/log/auth.log"
THRESHOLD=5
TIME_PERIOD="10 minutes"

# Get the current time and time period ago in seconds since epoch
CURRENT_TIME=$(date +%s)
TIME_PERIOD_AGO=$(date --date="$TIME_PERIOD ago" +%s)

# Count failed login attempts in the specified time period
FAILED_ATTEMPTS=$(sudo awk -v current_time="$CURRENT_TIME" -v time_period_ago="$TIME_PERIOD_AGO" '
BEGIN { count=0 }
/Failed password for/ {
    # Extract the timestamp from the log
    split($1" "$2" "$3, timestamp, " ");
    log_time=mktime(gensub(/[:-]/, " ", "g", timestamp[1]) " " timestamp[2] " " timestamp[3] " " timestamp[4] " " timestamp[5] " " timestamp[6]);

    # Count only if the log time is within the specified period
    if (log_time >= time_period_ago && log_time <= current_time) {
        count++;
    }
}
END {
    print count
}' "$LOG_FILE")

# Debug output (optional)
echo "Current Time: $(date -d @$CURRENT_TIME)"
echo "Time Period Ago: $(date -d @$TIME_PERIOD_AGO)"
echo "Failed Attempts: $FAILED_ATTEMPTS"

# Check if failed attempts exceed the threshold or if there are no failed attempts
if [[ ! "$FAILED_ATTEMPTS" =~ ^[0-9]+$ ]]; then
    echo "UNKNOWN: Unable to determine failed login attempts"
    exit 3
elif [ "$FAILED_ATTEMPTS" -ge "$THRESHOLD" ]; then
    echo "CRITICAL: $FAILED_ATTEMPTS failed login attempts in the last $TIME_PERIOD"
    exit 2
elif [ "$FAILED_ATTEMPTS" -eq 0 ]; then
    echo "OK: No failed login attempts in the last $TIME_PERIOD"
    exit 0
else
    echo "WARNING: $FAILED_ATTEMPTS failed login attempts in the last $TIME_PERIOD"
    exit 1
fi
```

* Made the script executable chmod +x /usr/lib/nagios/plugins/check_ssh_logins.sh

* Manually execute the script to ensure it runs without errors.
``` sudo /usr/lib/nagios/plugins/check_ssh_logins.sh ```

![image](https://github.com/Hayden9993/group-d/assets/64877434/2b23c939-ce65-4d5c-b803-312f95e12827)


#### Added this check command with all the other check commands inside db, mgmt, backup, app in the nrpe.cfg file 
``` 
command[check_ssh_logins]=/usr/lib/nagios/plugins/check_ssh_logins.sh
```

* This example is from mgmt server 

![image](https://github.com/Hayden9993/group-d/assets/64877434/92982489-789a-423f-b9e4-70b9694fa88c)

## Mgmt Server
* Edited the NRPE configuration file ```/etc/puppetlabs/code/modules/nrpe/files/nrpe.cfg ```

``` sudo systemctl restart nagios-nrpe-server ```


### Make Nagios check inside puppet module

#### Inside existing config.pp file
```
nagios_hostgroup {"Check-SSH-Logins":
  target => "/etc/nagios3/conf.d/ppt_hostgroups.cfg",
  mode => "0444",
  alias => "Check failed ssh logins",
  members => "db-d, mgmt-d, app-d, backup-d",
}
```


```nagios_service { "ssh_failed_logins":
  service_description => "SSH Failed Logins",
  hostgroup_name => "Check-SSH-Logins",
  target => "/etc/nagios3/conf.d/ppt_services.cfg",
  check_command => "check_nrpe!check_ssh_logins",
  max_check_attempts => 3,
  retry_check_interval => 1,
  normal_check_interval => 5,
  check_period => "24x7",
  notification_interval => 30,
  notification_period => "24x7",
  notification_options => "w,u,c,r",
  contact_groups => "slackgroup",
  mode => "0444",
}
```

* Test puppet agent ```  sudo /opt/puppetlabs/puppet/bin/puppet agent --test ```
* Restart nagios3

#### Current error while testing

![image](https://github.com/Hayden9993/group-d/assets/64877434/4c75d793-4c15-459c-bb45-b136d6c56d98)

### Troubleshooting!

``` All the issues and troubleshooting on this page: ```https://github.com/Hayden9993/group-d/wiki/Issues-with-creating-a-Nagios-Check-to-Monitor-SSH-Logs```


### All the checks are running!

![image](https://github.com/Hayden9993/group-d/assets/64877434/9a607a6b-0403-4b56-8c89-41eaca7853c4)

### Tools and Systems Used
* Bash scripting
* NRPE
* Nagios
* Puppet

### Challenges Faced
* Writing a reliable script to monitor SSH failed logins.
* Configuring NRPE and Nagios to properly execute and display the check results.
* Troubleshooting issues related to script execution and Nagios configuration.

### Lessons Learned
* The importance of monitoring SSH failed logins to enhance security.
* How to use NRPE and Nagios for remote system monitoring.
* The critical need for robust troubleshooting skills to resolve configuration issues.


### Date resolved Jun 11 15:38:01 2024