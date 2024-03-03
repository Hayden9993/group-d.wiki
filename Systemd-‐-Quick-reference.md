![image](https://github.com/Hayden9993/group-d/assets/125922692/383ef956-fa0e-456c-b045-f4352d899be8) 

# Service file formatting

Required fields
- [unit] -*contains description and required state for service to run*
- [service] -*points to script for service to run and details other key runtime variables*

# Regular Operation

Start a service: 
``` systemctl start <service.service> ```
 
View service status:
``` systemctl status <service.service> ```
 
Stop a service:
``` systemctl stop <service.service> ```
 
Restart a service:
``` systemctl restart <service.service> ```
- --user can be added to attribute restart to a user
 
Reload a service:
``` systemctl reload <service.service> ```
 
*The difference between restart and reload*
*Reload only reloads the configuration*
*restart stops and then starts the service*
 
List all units of a given type:
``` systemctl list-units --type <unit type> -all ```
 
View logs from a service:
``` journalctl -u <service> -e ```
- -u parameter specifies a given service
- -e jump to end of file with most recent logs
 
Control whether service loads on boot
``` systemctl enable/disable <service> ```

# Key terminology

**Target**
 
- *Group of units*
  
**Path**
 
- *Route to file or directory*
 
**Scope**

- *External processes not started by systemd*
 
**Snapshot**
 
- *systemd saved state*
 
