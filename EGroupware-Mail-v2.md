## EGroupware Mail v2 - containerized Stalwart mail-server for EGroupware

> EGroupware Mail v2 replaces Dovecot and Postfix of [EGroupware Mail](https://github.com/EGroupware/egroupware/wiki/EGroupwareMail) with the modern all-in-one mail-server [Stalwart](https://stalw.art/).

#### EGroupware Mail v2 is a containerized mail server based on Stalwart (IMAP, JMAP, SMTP, Sieve), managed by EGroupware:
* simple installation through the ```egroupware-mail2``` Linux package (Debian 13, Ubuntu 24.04 and 26.04, Rocky Linux 9 and 10)
* automatic creation of mailboxes for new users
* manage aliases and forwards for existing users
* set primary mail domain and alias domains
* integration happens via JMAP, **Stalwart does not use the EGroupware database** (MariaDB/MySQL)
* the web interface of Stalwart is available under ```https://<your-egroupware-domain>/stalwart/```
* automatic configuration as **EGroupware Mail** account for all users (existing users need to be manually activated!)

> ```egroupware-mail2``` conflicts with ```egroupware-mail``` (Dovecot and Postfix): only one of them can be installed. There is currently no migration of existing mailboxes, so use it for new installations.

### Installation requirements:
* ```egroupware-docker``` (>= 26.1) Linux package installed on the same machine, it provides Docker, the web-server (Nginx) and EGroupware
* EGroupware is served under a fully qualified domain name (eg. egroupware.example.org), it is also used as hostname of the mail-server
* Debian 12 is not supported: its Docker (20.10) can not unpack the Stalwart image

### Installation instructions
Set the domain of your EGroupware and the initial mail domain **before** installing the package:
```
HTTP_HOST=egroupware.example.org MAIL_DOMAIN=example.org apt install egroupware-mail2
```
or for Rocky Linux:
```
HTTP_HOST=egroupware.example.org MAIL_DOMAIN=example.org dnf install egroupware-mail2
```
* ```HTTP_HOST``` is the fully qualified domain name of EGroupware (default: ```hostname -f```), it must contain a domain
* ```MAIL_DOMAIN``` is the initial mail domain (default: ```egroupware.local```, which is only good for tests)

The installation
* generates a random password for a service account ```stalwart@<MAIL_DOMAIN>```, which is used by EGroupware and for the login to the Stalwart web interface (stored in ```/etc/egroupware-mail2/.env```, **back that file up**)
* uses the certificate of your web-server (see [certificate](#4-certificate)), if it finds a usable one, otherwise it creates a self-signed one
* adds the proxy for Stalwart (JMAP, web interface) to the EGroupware Nginx server block, so no additional port or certificate is needed for them
* creates the **EGroupware Mail** account in EGroupware

A failed or incomplete setup (eg. because of a wrong HTTP_HOST) can be repeated with:
```
HTTP_HOST=egroupware.example.org MAIL_DOMAIN=example.org dpkg-reconfigure egroupware-mail2
```
(on Rocky Linux: ```HTTP_HOST=... MAIL_DOMAIN=... dnf reinstall egroupware-mail2```)

### Further configuration steps:

##### 1. activate mailbox of existing users: Admin > Accounts > right click on user > Mail account > Aliases+Forwards tab
  * add email address with a domain matching the one from IMAP tab
  * check ```email account active``` behind email address
  * optionally add further aliases or a forward
  * save the account
![](https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/edit-mail-account.png)

EGroupware syncs accounts, aliases and groups into Stalwart:
* the primary Stalwart account of each EGroupware user is ```<account_lid>@<MAIL_DOMAIN>```
* addresses of a user in other domains become aliases of that account
* only synced addresses are accepted by Stalwart: mail to an address unknown to EGroupware is rejected, mail to a synced alias is delivered

> if you only want to test mail with EGroupware by sending internal mails you don't need to do the following ones just now

##### 2. if the server not already has an external IP address, create the following port-forwards on your router
  * SMTP 25 (incl. StartTLS) for incoming mails / MX
  * IMAP(S) 143 and 993 for IMAP clients (eg. Thunderbird)
  * SUBMISSION 587 for clients (eg. Thunderbird) to send mails
  * SMTPS 465 for submission with implicit TLS for clients to send mails
  * Sieve 4190 (optional, you can always use EGroupware to set vacation notices or filter rules)
  * POP(S) 110 and 995 (optional, better use IMAP anyway)

JMAP and the web interface are only reachable via the web-server (443), Stalwart itself listens for them only on 127.0.0.1:8081.

##### 3. change the automatic created dummy mail-domain "egroupware.local" to your real domain:
  * if you did not set ```MAIL_DOMAIN``` during installation: add your domain in the Stalwart web interface and change the domain under the ```EGroupware Mail``` account: Admin > Accounts > right click a user > Mail account > IMAP tab
  * change MX record of that domain to point to your servers external IP address or the one of your router
  * further domains have to be added in Stalwart first, then they can be used in an **alias** and for primary Email addresses in accounts too

##### 4. certificate
Stalwart uses the certificate of your web-server for IMAPS, POP3S, SMTPS and Sieve, so mail clients trust it.
The installation looks for a certificate valid for ```HTTP_HOST``` in ```/etc/letsencrypt/live/<HTTP_HOST>/``` (Let's Encrypt via certbot) and then in the ```ssl_certificate``` lines of the active Nginx configuration and copies it to ```/etc/egroupware-mail2/certificate.pem``` and ```certificate.key```.

* **Let's Encrypt**: a deploy hook ```/etc/letsencrypt/renewal-hooks/deploy/egroupware-mail2``` is installed, which copies the renewed certificate and restarts Stalwart (Stalwart only reads the certificate on start). It is removed when the package is removed.
* **other certificate**: after renewing it, copy it to ```/etc/egroupware-mail2/certificate.pem``` and ```certificate.key``` (key owned by ```root:2000```, mode 640) and restart: ```cd /etc/egroupware-mail2; docker compose restart```
* **no usable certificate found**: a self-signed one is generated and the EGroupware mail account does not verify it. Get a certificate first (eg. with certbot) and repeat the setup (see above). A certificate which is not self-signed is never replaced by the installation.

##### 5. use a smarthost / mail relay to send outgoing mail through (eg. for better reputation then your dynamic IP)
Outgoing mail is sent by Stalwart directly. To route it through a relay configure an outbound route / relay in the Stalwart web interface, see the [Stalwart documentation](https://stalw.art/docs/).

##### 6. for anti-spam and anti-virus we recommend to use an external service:
* [SpamTitan services hosted by EGroupware GmbH](https://www.egroupware.org/de/preise#spamtitan)
* some firewall products also offer spam- and virus-protection for mail
* or a local [Proxmox Mail Gateway](https://proxmox.com/en/proxmox-mail-gateway)

Stalwart also has its own spam filter, see its web interface and documentation.

### Administration
* web interface: ```https://<HTTP_HOST>/stalwart/```
* login with the service account ```stalwart@<MAIL_DOMAIN>```, its password is ```STALWART_SERVICE_PASSWORD``` in ```/etc/egroupware-mail2/.env```
* ```STALWART_RECOVERY_ADMIN``` in the same file is a break-glass login, if the service account can not be used

### Further information:
* mailboxes, data and the Stalwart configuration are stored under ```/var/lib/egroupware-mail2``` (you need to backup that, together with ```/etc/egroupware-mail2/.env```)
* the container configuration is in ```/etc/egroupware-mail2```, put your changes into ```docker-compose.override.yml``` there (eg. to use a different image or a private registry), not into ```docker-compose.yml```
* the override file also sets ```STALWART_UPDATE_ROLE_PERMISSIONS=true```, so Stalwart adds the permissions of new releases to its default roles on start
* the Nginx proxy is ```/etc/egroupware-mail2/nginx.conf```, included via ```/etc/nginx/app.d/egroupware-mail2.conf```
* the image ```stalwartlabs/stalwart:v1-alpine``` follows the current Stalwart v1 release: update with ```cd /etc/egroupware-mail2; docker compose pull; docker compose up -d```, a package update does that too

### Known problems / trouble shooting
* Stalwart logs: ```docker logs -f egroupware-mail```
* the setup stops with "is NOT a fully qualified domain name": ```HTTP_HOST``` needs a domain, repeat the setup with a correct one
* ```https://<HTTP_HOST>/jmap/session``` answers 502: the container is not running, check ```cd /etc/egroupware-mail2; docker compose ps``` and the logs
* ask for help under [EGroupware Mail category in our forum](https://help.egroupware.org/c/apps/egroupwaremail) or [buy a support budget from EGroupware GmbH](https://www.egroupware.org/en/egroupware-support/)
