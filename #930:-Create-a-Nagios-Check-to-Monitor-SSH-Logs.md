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


