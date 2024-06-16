#### After a quick look found a filldisk file on the /var/tmp directory

![image](https://github.com/Hayden9993/group-d/assets/125922692/c9afe4a6-a5ca-4ae1-9f66-87088eb01e15)

#### The other large files were the ubuntu installs that were on the owncloud account managers data file This could end up being a problem and may need to be revisited in future but should be fine for now

![image](https://github.com/Hayden9993/group-d/assets/125922692/983eb78a-7b3e-4278-ae35-d468fdaabe53)

### Tools and Systems Used

* Nagios: For monitoring disk space.
* Bash Scripting: To identify and remove unnecessary files.
* Linux Commands: du, grep, rm, kill, ps, etc.

### Challenges Faced

* Identifying the exact process generating unnecessary files.
* Ensuring that the removal of files did not affect the system's critical functions.
* Managing large files within the OwnCloud account manager's data file without causing disruption.

### Lessons Learned

* Regular monitoring and proactive management of disk space are essential.
* Understanding and tracing processes to their root cause is crucial in resolving persistent issues.
* Effective communication and documentation help in managing and resolving issues efficiently.
* It is important to review and manage large files within system directories to prevent future issues.
