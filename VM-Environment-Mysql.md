# Mysql Databases

There are two instances of mysql-server running in parallel on the VM. The reasoning for having a dual instance on the same machine is to allow for a backup/restore methodology in the case a database goes down. The methodology in short is to have each write to a database occur to both instances and each read will be based on pairing a particular database with one of our applications (web or android). In the case of one mysql instance being unreachable by an application, it will fall back to the other. With this mirroring it will allow for us to avoid potential down time and easier restoration of data.

Normally this arrangement would be done on two different machines so that there wouldn't be one point of failure but with the limitation of having only one VM we emulate the desired set up by running multiple mysql instances as a test of our concept. To do so we utilize mysql's official solution for multiple instances which is called: **mysqld_multi**

The following is a step by step process of setting this up:

**Do note that the following instructions are targeted towards systems running Ubuntu but can be generally applied to systems that run some form of Linux distribution albeit with differences depending on the distribution. The following does not go through the build process of mysql.**

1. To install mysql on Ubuntu the command is: `sudo apt install mysql-server-$VERSION`. For us the `$VERSION` was 5.7. This will set up the default mysql service and will more or less run right out of the box.

2. To begin configuring for multiple instances we must make changes to **my.cnf** which is the main configuration file for mysql located normally in `/etc/mysql`. Rather than editing the my.cnf file directly, make a copy of it (as my.cnf.old for example) so you can keep the original working configuration for reference.

3. The my.cnf file is organized in groups such that you can create multiple groups with their own configurations. We will be using this concept of groups to configure each of our instances (each group is essentially one of our instances). The following is an example of the new my.cnf configuration to illustrate this step:
    ```
    [mysqld]
    user	    = mysql
    pid-file	= /var/run/mysqld/mysqld.pid
    socket	= /var/run/mysqld/mysqld.sock
    port	    = 3306
    datadir	= /var/lib/mysql
    [mysqld1]
    user	    = mysql
    pid-file	= /var/run/mysqld/mysqld1.pid
    socket	= /var/run/mysqld/mysqld1.sock
    port	    = 3307
    datadir	= /data/mysql/mysql1
    [mysqld2]
    user	    = mysql
    pid-file	= /var/run/mysqld/mysqld2.pid
    socket	= /var/run/mysqld/mysqld7.sock
    port	    = 3308
    datadir	= /data/mysql/mysql2

    # user specifies the user that will be running the instance
    # pid-file is file which the server writes the process ID
    # socket is the socket file
    # port is the port number that this instance will be using
    # datadir is the location of the data for the database
    ```
Each group is defined by each square bracket enclosed name. [mysqld] is the default group and is the only group you'll expect to see the original my.cnf. It defines the behaviour of the mysql service (the mysql instance you get when you do `sudo systemctl start mysql`). There are two additional groups [mysqld1] and [mysqld2]. These will be our dual instances. The parameters above are the minimal required ones to be able to start an instance. The values used for each group should be unique. Sharing the parameters between groups is not typically a good idea especially for the datadir setting unless you plan to replicate a main database across the instances.

4. After defining the two groups we need to initialize the data directories for each database instance. We do this by `mysqld --initialize --user=mysql --datadir=/data/mysql/mysql1`

5. At this point you are able to start and partly manage the instances. Using `mysqld_multi [start|stop|report|reload]` you can manage the instances similarly what you can do when you start/stop/reload a service. However we still need to do a bit more configuration. When managing multiple instances it is sensible to create a user specifically to do this on each of the instances. The my.cnf configuration has a special group to define these credentials and the binaries used when running `mysqld_multi`. Add the following to the my.cnf configuration file:

    ```
    [mysqld_multi]
    mysqld     = /usr/bin/mysqld_safe
    mysqladmin = /usr/bin/mysqladmin
    user       = multi_admin
    password   = multipass
    ```

    Now we can go ahead and create the multi_admin user on each of the instances who will be the user managing them. After        creating the user we will also need to give it enough privileges to be able to do the managing. In particular we need to add      the privilege to allow it to shutdown the instance. We can do so with:

    ```
    mysql> GRANT SHUTDOWN ON *.* TO 'multi_admin'@'localhost' IDENTIFIED BY 'multipass';
    mysql> FLUSH PRIVILEGES;
    ```

6. Now everything is set up to do basic management of our two instances. The only thing to note is that the init.d scripts which run on startup for the system will be starting up the default mysql service and not the instance we just configured. There are modifications we can make to the init.d script for mysql to work with our instances but that and other topics such as running multiple instances of differing versions aren't covered here. For more information please visit the links in the reference section below.

***

## Mysqld_multi usage examples

```
$ mysqld_multi report
Reporting MySQL servers
MySQL from group: mysqld1 is not running
MySQL from group: mysqld2 is not running

$ mysqld_multi start

$ mysqld_multi report
Reporting MySQL servers
MySQL from group: mysqld1 is running
MySQL from group: mysqld2 is running

$ mysqld_multi stop 1,2

$ mysqld_multi report
Reporting MySQL servers
MySQL from group: mysqld1 is not running
MySQL from group: mysqld2 is not running
```

## Connecting to the instances

Connecting to the instances nearly the same as connecting to a regular instance. The differing portion is specifying the port number of the instance as it isn't the default: `mysql --host=myhostname.ca -u username -p --port=9999 testdb`

## References

[Percona mysqld_multi tutorial](https://www.percona.com/blog/2014/08/26/mysqld_multi-how-to-run-multiple-instances-of-mysql/)

[Mysql official documentation on multiple instances](http://dev.mysql.com/doc/refman/5.7/en/multiple-servers.html)