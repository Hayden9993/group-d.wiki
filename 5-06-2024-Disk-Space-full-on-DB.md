## Event Summary:
The database server's disk space was critically full, which impacted the performance and availability of the database services.

###  Date Discovered:
June 5, 2024

### Status
Resolved

### Impact
The downtime affected all users' ability to access the OwnCloud service, leading to significant service disruption.

### Detection
The issue was detected during regular monitoring and was confirmed by a Nagios alert and user reports.

### Root Causes

* Inactive firewall.
* Syntax error in the OwnCloud configuration file.
* Excessive database connections due to a spam bot.

### Trigger:
The immediate trigger was a combination of firewall inactivity and configuration errors.

# Resolution Steps

### Noticed at 11:36 that the disk space was Critical via nagios 
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/a8d46d2b-901d-4862-aa84-690d483a3c2a)

### looking for files that are taking up all the disk space
  
Started at root and looked for which directory had the largest size ```du -cha --max-depth=1 / | grep -E "M|G"```
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/c84f7692-674e-4a51-97ae-eaa3a659be97)
  
_From the output of this command we can see that /root has 27G which is a lot of space for it to be using_
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/c8551b20-512b-4566-bfe2-e0227659a1f8)
  
There seems to be a bunch of filldisk files in root that aren't needed and are taking up space
  
### Removing filldisk files
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/65575714-237c-4dc1-9dd0-36241bf13da1)

After removing files some reappear after a while
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/a9ba5c42-f406-4f9c-b539-0f7d7546f93b)
  
This means there is likely a script running that is making them
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/e2a7d281-db01-401e-9315-ba8dee81b2d4)
  
This dd process looks to be the culprit upon further research as it seems to be a file copying process
  
### Killing dd process
  
The process id of dd appears to be changing every 20 seconds or so as the process seems to appear and reappear which could be another script calling it
we may have to find the parent process
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/c4de877c-f9a4-4eb6-8d34-b1ba1deeb85c)
  
the parent id of the dd proccess seems to be 19810
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/d60c4656-0028-471b-8800-29d59d6f486b)
  
after inspecting the command name of the parent process it appears to be the su command which is not very helpful but we can try to kill that process
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/1e3438b6-5fcf-4dbe-aa94-31d559897ff0)
  
This did not change anything. Another interesting thing about the dd and su processes is that they share the terminal pts/0 so killing all processes using that terminal could work
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/08d65b16-26df-4931-9938-9b06eae800a2)
  
![image](https://github.com/Hayden9993/group-d/assets/125922692/17af49e7-0b14-40b9-9d0a-59f9ef3a8aea)
  
That seems to have worked and no more filldisks are being made

### Correspondence with Affected Parties:

* Communicated the issue and resolution steps with the manager via Teams.
* Updated the status in the project documentation.

### Timeline

* 11:36 AM: Disk space issue detected via Nagios.
* 12:00 PM: Identified large files in the /root directory.
* 12:30 PM: Removed unnecessary files.
* 1:00 PM: Identified and killed the culprit process.
* 1:30 PM: Verified resolution and updated documentation.

### Action Items

* Implement regular disk space monitoring and cleanup procedures.
* Review and update scripts running on the server to prevent similar issues.
* Ensure detailed documentation and communication channels are maintained.

### Tools and Systems Used

* Nagios: For monitoring disk space.
* Bash Scripting: To identify and remove unnecessary files.
* Linux Commands: du, grep, rm, kill, ps, etc.

### Challenges Faced

* Identifying the exact process generating unnecessary files.
* Ensuring that the removal of files did not affect the system's critical functions.

### Lessons Learned

* Regular monitoring and proactive management of disk space are essential.
* Understanding and tracing processes to their root cause is crucial in resolving persistent issues.
* Effective communication and documentation help in managing and resolving issues efficiently.

### Date Resolved:
June 5, 2024

  