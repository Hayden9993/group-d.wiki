## First tested the user creation manually by using the command on app-d 

``` sudo -u www-data ./occ user:add ```

* Helpful link : [User-Commands ](https://doc.owncloud.com/server/next/admin_manual/configuration/server/occ_command.html#user-commands)

## Created the script under root directory in the file add_users.sh

![image](https://github.com/Hayden9993/group-d/assets/64877434/9a652488-ab62-4632-a317-835f619e6ec5)

```
#!/bin/bash

cd /var/www/owncloud
for ((i=1;i<=20;i++));
do
  if [[ $i -lt 10 ]]; then
        num="0$i"
  else
        num=$i
  fi
  username="ocuser$num"
  export password=$(openssl rand -base64 12)
  echo "$username : $password" >> users.txt
  sudo -u www-data OC_PASS=$password php occ user:add \
        --password-from-env \
        $username
done
```

* Run the script and check if the users created
``` ./add_users.sh ```


### Users creation successful on Owncloud

![image](https://github.com/Hayden9993/group-d/assets/64877434/dc39aaa3-746a-4b94-b808-8fd4b4dd20ed)


### Tools and Systems Used
* Owncloud
* Bash scripting
* OpenSSL for generating random passwords
* OCC command-line tool

###  Challenges Faced
* Ensuring the script properly handles the creation of usernames with leading zeros.
* Automating the user creation process securely with randomly generated passwords.

### Lessons Learned
* Automating repetitive tasks can save significant time and reduce the risk of human error.
* Proper scripting techniques and error handling are essential for creating reliable automation scripts.

### Date Resolved: 29 May 2024 at 12:09:07 
