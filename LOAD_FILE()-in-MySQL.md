So we're going to store rulesets and character sheets on the databases as BLOB (Binary Large Object) files, which are essentially just the binary data in the files stored as is. MySQL's [LOAD_FILE()](http://dev.mysql.com/doc/refman/5.7/en/string-functions.html#function_load-file) function is what we'll use to load the ruleset and character sheet files into the database.

LOAD_FILE() loads the binary data in the file and returns it as a string. We can then select the data into a dumpfile as
`SELECT sheet_file FROM sheets WHERE sheet_id=1 INTO DUMPFILE '/tmp/file.bin'` to create a copy of the original binary data.

###  secure-file-priv
LOAD_FILE() can only load files from the directory specified by the system variable [secure_file_priv](https://dev.mysql.com/doc/refman/5.7/en/server-system-variables.html#sysvar_secure_file_priv), which limits the effect of data import and export operations. On Debian systems, this is by default set to /var/lib/mysql-files. I added to /etc/mysqld/my.cnf for each instance of the database the following line:
`secure_file_priv =`. This will enable us to load files from any directory. This might prove unnecessary, and we could just change it back, but it's nice for convenience as the student account we're using to SSH into the VM doesn't have access to the /var/lib/mysql-files directory.
Note that `secure_file_priv` can also be set when the mysql server is started, but it's better to overwrite the default value in case the server restarts automatically (as it apparently did a couple of weeks ago).

### AppArmor
There was, however, another obstacle in our trying to load files: [AppArmor](https://wiki.ubuntu.com/AppArmor). It's a kernel-integrated security system that controls how applications can access the file system. Basically, it really doesn't want MySQL (among other applications) to load files (or, indeed, to do anything with files) outside of the restrictions it places on us. AppArmor has a policy file for MySQL in /etc/apparmor.d which defines what parts of the file system the MySQL process is allowed to access, and we can edit it to specify which directories are okay, but for now I just disabled AppArmor entirely for MySQL:  
`sudo ln -s /etc/apparmor.d/usr.sbin.mysqld /etc/apparmor.d/disable/`   
`sudo apparmor_parser -R /etc/apparmor.d/usr.sbin.mysqld`  
This just creates a symbolic link in AppArmor's disable directory and then reloads its MySQL profile, basically disabling it. To reactivate it we would just do  
`sudo rm /etc/apparmor.d/disable/usr.sbin.mysqld`   
`sudo apparmor_parser -r /etc/apparmor.d/usr.sbin.mysqld`  

So with those safeguards disabled we can use the LOAD_FILE() function willy-nilly. We might want to re-enable them eventually, once we have a clear idea of how and from where we'll be loading the BLOB files, but for now it should be fine. There is a security concern in that if our database is compromised an attacker could potentially be able to access almost any directory on the VM, but since the database is really the only important thing on the VM it probably doesn't really matter.

References:

http://dev.mysql.com/doc/refman/5.7/en/blob.html

http://dev.mysql.com/doc/refman/5.7/en/select-into.html

https://blogs.oracle.com/jsmyth/entry/apparmor_and_mysql

http://www.cyberciti.biz/faq/ubuntu-linux-howto-disable-apparmor-commands/