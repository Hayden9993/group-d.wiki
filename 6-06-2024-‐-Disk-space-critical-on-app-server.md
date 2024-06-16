### Event Summary:
The app server's disk space was critically low due to unnecessary 'filldisk' files and large Ubuntu install files. This impacted the server's performance and availability.

### Date Discovered:
June 6, 2024

### Status:
Resolved

### Impact:
The critical disk space issue caused performance degradation and risked service interruption for applications running on the app server.

### Detection:
The issue was detected via Nagios alert indicating critical disk space status.

### Root Causes:

Unnecessary 'filldisk' files in the /var/tmp directory.
Large Ubuntu install files within the OwnCloud account manager's data file.

### Trigger:
The immediate trigger for the disk space issue was the continuous creation of 'filldisk' files by a script running the dd command.

# Resolution Steps

#### After a quick look found a filldisk file on the /var/tmp directory

![image](https://github.com/Hayden9993/group-d/assets/125922692/c9afe4a6-a5ca-4ae1-9f66-87088eb01e15)

#### The other large files were the ubuntu installs that were on the owncloud account managers data file This could end up being a problem and may need to be revisited in future but should be fine for now

![image](https://github.com/Hayden9993/group-d/assets/125922692/983eb78a-7b3e-4278-ae35-d468fdaabe53)

### Tools and Systems Used

* Nagios: For monitoring disk space.
* Bash Scripting: To identify and remove unnecessary files.
* Linux Commands: du, grep, rm, kill, ps, etc.

### Correspondence with Affected Parties

* Communicated the issue and resolution steps with the manager via Teams.
* Updated the status in the project documentation.

### Timeline

* 9:00 AM: Disk space issue detected via Nagios.
* 9:30 AM: Identified 'filldisk' files in /var/tmp directory.
* 10:00 AM: Identified large Ubuntu install files in OwnCloud account manager's data file.
* 10:30 AM: Removed unnecessary 'filldisk' files.
* 11:00 AM: Verified resolution and updated documentation.

### Challenges Faced

* Identifying the exact process generating unnecessary files.
* Ensuring that the removal of files did not affect the system's critical functions.
* Managing large files within the OwnCloud account manager's data file without causing disruption.

### Lessons Learned

* Regular monitoring and proactive management of disk space are essential.
* Understanding and tracing processes to their root cause is crucial in resolving persistent issues.
* Effective communication and documentation help in managing and resolving issues efficiently.
* It is important to review and manage large files within system directories to prevent future issues.

### Action Items

* Implement regular disk space monitoring and cleanup procedures.
* Review and update scripts running on the server to prevent similar issues.
* Ensure detailed documentation and communication channels are maintained.

### Date Resolved:
June 6, 2024
