## What's new in EGroupware 16.1
It contains many improvements AND lot's of bugfixes over the 14.3 release. To name a few:
* Calendar: complete rewrite of user interface for improved functionality, drag&drop, context menu
* Mobile: new mobile phone and tablet user interface offering compact display for mobile phones
* Desktop: new brighter desktop template, lots of work on usebility and look & feel
* Mail/InfoLog: PGP end-to-end encryption using Mailvelope plugin (InfoLog requires EPL subscription)
* eSync: update to Z-Push 2.3 fixing several Android problems and allows Outlook 2013/6 sync

## Installation requirements
* PHP 5.4 required, PHP 7.0 or 5.6 recommended
* MariaDB 5.1+ incl. Galera Cluster, recommended 10.1 or
* MySQL 5.1+, recommended 5.7 or
* PostgreSQL 9.1+

## Installation instructions
* [Community version English](http://www.egroupware.org/fileadmin/files/installation-support/EN-CE-Installation.html), [Deutsch/German](http://www.egroupware.org/fileadmin/files/installation-support/DE-CE-Installation.html), [EPL Version English](http://www.egroupware.org/fileadmin/files/installation-support/EN-Stylite-EPL-Installation.html), [Deutsch/German](http://www.egroupware.org/fileadmin/files/installation-support/DE-Stylite-EPL-Installation.html)
* [Open Build Service](https://software.opensuse.org/download.html?project=server%3AeGroupWare&package=egroupware-epl) repository via package management of your Linux distribution is our **prefered installation method**, because of easy of permanent updates
* [Installation with Git](https://github.com/EGroupware/egroupware/blob/16.1/README.md) & myrepos via Github
* [Archives](https://github.com/EGroupware/egroupware/releases) (not recommended, because difficult to update!) 

## Please note / Erata
* when updating from previous version eSync (Active Sync) profiles have to be deleted on device and recreated
(CalDAV/CardDAV is NOT affected)!