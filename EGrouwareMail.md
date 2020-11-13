## EGroupware Mail - containerized mail-server for EGroupware 

> EGroupware was traditionally just a mail clients, with the ability to manage a mail server, if you integrated it manually.

#### EGroupware Mail is a containerized mail server using up-to-date Dovecot and Postfix, both managed by EGroupware:
* simple installation through ```egroupware-mail``` Linux package (currently only Debian/Ubuntu)
* automatic creation of mailboxes for new users
* manage aliases and forwards for existing users
* set primary mail domain and alias domains
* integration happens through the MariaDB/MySQL database
* automatic integration with EGroupware push server
* automatic configuration as **EGroupware Mail** account for all users (existing users need to be manually activated!)

### Installation requirements:
* ```egroupware-docker``` (>= 20.1) Linux package installed on same machine
* MariaDB / MySQL either running on host or MariaDB in a container (20.1+)
* Accounts stored in SQL and authentication against these accounts (other authentication eg. AD can be configured in Dovecot)

### Installation instructions
> If you run MariaDB/MySQL on the host (installation updated from before 20.1) you need to make sure root can access the DB without entering a password, eg. by creating the following /root/.my.cnf file:
```
[client]
user = root
password = your-secret-password
```
* run: ```apt update && apt install egroupware-mail```

### Further configuration steps:
> if you only want to test mail with EGroupware by sending internal mails you don't need to do all this yet
* if the server not already has an external IP address, create the following port-forwards on your router
  * SMTP(S) 25 and 465 for incoming mails / MX
  * IMAP(S) 143 and 993 for IMAP clients (eg. Thunderbird)
  * SUBMISSION 587 for clients (eg. Thunderbird) to send mails
  * Sieve 4059 (optional, you can always use EGroupware to set vacation notices or filter rules) 
* change the automatic created dummy mail-domain "egroupware.local" to your real domain:
  * change MX record of that domain to point to your servers external IP address or the one of your router
  * edit domain under ```EGroupware Mail``` account: Admin > Accounts > right click a user > Mail account > IMAP tab
* add an officially recognized certificate eg. the Lets Encrypt one used by your web-server
  * uncomment and modify the following lines in /etc/egroupware-mail/docker-compose.override.yml
  * restart the containers: ```cd /etc/egroupware-mail; docker-compose up -d```
```
services:
  mail:
    volumes:
      # to use a recognized (not self-signed) certificate, add it here (certificate.pem is the certificate plus the chain!)
      # eg. to use the one created by LetsEncrypt's Certbot for the webserver use the following (replace your domain!)
      - /etc/letsencrypt/live/egw.example.org/privkey.pem:/etc/dovecot/certificate.key
      - /etc/letsencrypt/live/egw.example.org/fullchain.pem:/etc/dovecot/certificate.pem
  smtp:
    volumes:
      # to use a recognized (not self-signed) certificate, add it here (certificate.pem is the certificate plus the chain!)
      # eg. to use the one created by LetsEncrypt's Certbot for the webserver use the following (replace your domain!)
      - /etc/letsencrypt/live/egw.example.org/privkey.pem:/etc/dovecot/certificate.key
      - /etc/letsencrypt/live/egw.example.org/fullchain.pem:/etc/dovecot/certificate.pem
```
* activate mailbox of existing users: Admin > Accounts > right click on user > Mail account > IMAP tab 
  * add email address with a domain matching the one from IMAP tab
  * check ```email account active``` behind email address
  * optionally add further aliases or a forward
  * save the account
![](https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/edit-mail-account.png)

### Known problems / trouble shooting
* Postfix container (egroupware-smtp) does not "find" it's mysql support
```
cd /etc/egroupware-mail
docker-compose logs -f
Attaching to egroupware-smtp, egroupware-mail
egroupware-smtp | Nov 13 07:40:56 egroupware-smtp postfix/postfix-script[69]: starting the Postfix mail system
egroupware-smtp | Nov 13 07:40:56 egroupware-smtp postfix/postlogd[72]: error: unsupported dictionary type: mysql
egroupware-smtp | Nov 13 07:40:56 egroupware-smtp postfix/master[1]: daemon started -- version 3.5.8, configuration /etc/postfix
egroupware-smtp | Nov 13 07:40:56 egroupware-smtp postfix/qmgr[71]: error: unsupported dictionary type: mysql
egroupware-smtp | Nov 13 07:40:56 egroupware-smtp postfix/pickup[70]: error: unsupported dictionary type: mysql
egroupware-mail | Nov 13 07:40:56 master: Info: Dovecot v2.3.10 (0da0eff44) starting up for imap, lmtp, sieve, pop3, submission
^C
root@ubuntu:/etc/egroupware-mail# docker-compose stop
Stopping egroupware-smtp ... done
Stopping egroupware-mail ... done
root@ubuntu:/etc/egroupware-mail# docker-compose rm -f
Going to remove egroupware-smtp, egroupware-mail
Removing egroupware-smtp ... done
Removing egroupware-mail ... done
root@ubuntu:/etc/egroupware-mail# docker-compose up -d
Creating egroupware-mail ...
Creating egroupware-smtp ...
Creating egroupware-mail
Creating egroupware-mail ... done
root@ubuntu:/etc/egroupware-mail# docker-compose logs -f
Attaching to egroupware-smtp, egroupware-mail
egroupware-smtp | Nov 13 07:47:21 egroupware-smtp postfix/postfix-script[69]: starting the Postfix mail system
egroupware-smtp | Nov 13 07:47:21 egroupware-smtp postfix/master[1]: daemon started -- version 3.5.8, configuration /etc/postfix
egroupware-mail | Nov 13 07:47:22 master: Info: Dovecot v2.3.10 (0da0eff44) starting up for imap, lmtp, sieve, pop3, submission
```
* ask for help under [EGroupware Mail category in our forum](https://help.egroupware.org/c/apps/egroupware-mail) or [buy a support budget from EGroupware GmbH](https://www.egroupware.org/en/egroupware-support/)