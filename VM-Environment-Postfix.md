# Postfix

There are particular pieces of our project that require the sending (optionally also to receive)  email from the server (account registration verification mainly) and in other to have this functionality we needed to have a mail transfer agent (MTA) to do so. While often referred to as a mail server, MTAs are simply one piece of the infrastructure (although MTAs usually encapsulate some of the other pieces, it perhaps better to allow for dedicated instances to handle specific responsibilities depending on the scale of your needs). To have a better idea of what comprises a mail server do read the link in the references on email infrastructure and the postfix basic setup tutorial.  

For our purposes we are only concerned with the ability to send mail. Receiving mail is not possible with the port set up of our VM and thus we do not do any testing in that regard. 

The following is a step by step process of setting up postfix with basic mail sending capability:

***Do note that the following instructions are targeted towards systems running Ubuntu but can be generally applied to systems that run some form of Linux distribution with likely minor differences in file locations and or package manager commands. The following does not go through the build process of postfix.***

1. To install postfix on Ubuntu the command is: `sudo apt install postfix`. Additionally you may want to install mailutils for mailx if you happen to not have the mail command already available on your system. The command to do so is `sudo apt install mailutils`

2. The default installation of postfix should be able to send mail at least locally on the system. In order to confirm this we can attempt to send mail from one user on the system to another. To create a new user to facilitate this test you may do the following:

    ```
    $ sudo useradd -m -s /bin/bash newUser
    $ sudo passwd newUser 
    ```

3. Once you have at least two users on the system, you can begin testing the default postfix setup. We will be doing this through the use of telnet on the localhost.

   First let use establish the connection with telnet with the localhost on port 25 which is the port for MTAs like postfix
   ```   
   $ telnet localhost 25
   ```

   On a successful connection you should see something like the following:
   ```
   Trying 127.0.0.1...
   Connected to localhost.
   Escape character is '^]'.
   220 localhost.localdomain ESMTP Postfix (Ubuntu)
   ```

   If you were unsuccessful then perhaps check if the postfix service has been started and if not start it:
   ```
   sudo postfix status
   sudo postfix start
   ```

   When you've been able to establish a connection we can now attempt to send an email locally on the system via smtp commands:
   ```
   ehlo localhost
   mail from: root@localhost
   rcpt to: newUser@localhost
   data
   Subject: My first mail on Postfix

   Hi,
   Are you there?
   regards,
   Admin
   . (Type the .[dot] in a new Line and press Enter )
   quit
   ```

   Now we can check if our newUser was able to receive the mail:
   ```
   su - newUser
   mail
   ```
   If we were successful then our mail server is in a working state albeit only capable of local mail.

4. Being capable of sending local mail is a start but sending mail to the outside world is more likely what is desired. The default configuration may not allow for this to occur. There are a few ways in which we can edit the postfix configuration:

   1. On Ubuntu you can configure postfix with `sudo dpkg-reconfigure postfix`. This will bring up a step by step configuration wizard that does the basic settings. This can be rather useful for those who are not yet initiated with the details of postfix.

   2. Postfix itself also comes with a few utilities that allow you to see what the current configuration parameters are as well as to set them. The main utility you will be using will be `sudo postconf`. Using it without any options will show the user what the current configuration is. Using the -e option will allow the user to edit a setting like so: `sudo postconf -e "home_mailbox = Maildir/"`. Using the -d option will show the user what are the default configurations for a particular setting: `sudo postconf -d home_mailbox`.

   3. Lastly you can manually edit the configuration file with any sort of text editor. The main configuration file for postfix is normally located in `/etc/postfix/main.cf`.

5. Now in order to allow for mail to be sent to external locations there are a couple configuration parameters that we'll need to be concerned with. The first is `smtpd_recpient_restrictions`. This is a parameter that dictates who we can send mail to (the rcpt line in our earlier telnet testing). By default the restrictions are set to only allow permitted networks to be sent to (permit_mynetworks being the setting for that) and any network that isn't a part of those networks will be rejected as unauthorized destinations (reject_unauth_destination being the setting for that). The server is also defaulted to only allow for authenticated clients to use it to send mail (permit_sasl_authenticated).
  
   We could simply remove those network restrictions and allow for the server to send mail to wherever it wants to but perhaps we would rather only allow for sending to locations we know about. The latter is what we prefer in case we may accidentally send mail to unwanted destinations. To do this we just have to add the network we want to send mail to, to the list of networks we recognize. These networks are held in the parameter `mynetworks`. Normally that parameter will hold the localhost as well the hostname of the system. If we were to say add gmail.com to mynetworks it would look similar to this after our addition: `mynetworks = 127.0.0.0/8 [::fff:127.0.0.0]/104 [::1]/127 gmail.com`

6. Now that we've done the basic set up to allow for external mail, we have to test it. Repeat the telnet testing process from step 3 but replace the rcpt with an external address instead and see if that works. If it did then your basic configuration is complete otherwise look at the mail logs in /var/log to try and debug the issue.

## Additional Setup

What we've done above is a very basic configuration. There are some addition things you might want. Some items we believe might be useful to set up would be:

1. sasl authenication - In the case you want to allow for external clients to make use of your mail server.

2. alias/domain mapping - This is a functionality that will allow to map users and domains to particular alias in order to manage the flow of mail. For example you can allow for mail addressed to a particular user on the server to be forwarded to another email (alias or domain).

3. Maildir vs Mbox - The way mail is stored by default on the system is in Mbox format where it's a singular file with all the mail in it where as Maildir records each mail separately in its own file.

The methods to configure these settings can be found in the below references should you wish to do them.

## References

[Explanations of various email infrastructure pieces ](https://dev.mutt.org/trac/wiki/MailConcept)

[Postfix Official Site](http://www.postfix.org/)

[Ubuntu Community Postfix Wiki Entry](https://help.ubuntu.com/community/Postfix)

[Ubuntu Community Postfix Basic Setup Tutorial](https://help.ubuntu.com/community/PostfixBasicSetupHowto)