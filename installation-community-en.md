
<hr>

<a href="http://www.egroupware.org" target="_blank">
<img src="https://my.stylite.de/egw/api/templates/default/images/logo.svg" alt="Stylite AG"></a>

<h1> 
EGroupware Community Edition Installation<br>
</h1>

<h2>EGroupware Community Edition Installation<br>
</h2>


<a id="I"><h3>Content</h3></a>
<ul>
  <li><a href="#K1">Short Overview</a></li>
  <li><a href="#K2">What do I need to backup, if I have a already running
   EGroupware Installation</a></li>
  <li><a href="#K3">Installation</a></li>
  <ul>
    <li><a href="#K4">RedHat and CentOS</a></li>
    <li><a href="#K5">SuSE (SLES and OpenSuSE)</a></li>
    <li><a href="#K6">Debian</a></li>
    <li><a href="#K7">Ubuntu</a></li>
  </ul>
  <li><a href="#K8">MySQL and PHP adjustments</a></li>
  <li><a href="#K9">Setup SSL (https) access to your EGroupware</a></li>
  <li><a href="#K10">Keeping your Installation up to date</a></li>
</ul>


<hr>

<a id="K1"><h3>Short Overview</h3></a>

<p>
The application EGroupware is external represented by a central webserver. A 
standard webbrowser is used as client.
Therefore the application EGroupware is universal available.
</p>

<p>
As data storage a SQL database and the web-server filesystem is used. 
</p>

<p>
The EGroupware itself consist of php-, javascript-, html- and css-programs,
that will be installed in a directory on the server filesystem. The default
installation directory is <em>/usr/share/egroupware/</em>.
</p>

<p>
The EGroupware installation workflow:
</p>

<ul>
	<li>provision a server with an operating system - preferable Linux</li>
	<li>installation of a web server software like apache (httpd)</li>
	<li>installation of the programming language “php” with the extensions 
	    “pear” and “pecl”</li>
	<li>installation of a sql database software</li>
	<li>installation of the EGroupware software itself</li>
	<li>configuration of the web server, “php” and the database server</li>
	<li>creation of the EGroupware database with tables and to execute the EGroupware
            setup steps</li>
</ul>

<p>
With the provision of the Community Edition repositories for various Linux distributions
the installation process is simplyfied and reduced to following steps:
</p>

<ul>
    <li>providing a Linux Server - now a minimal installation is sufficient, which
        most distributions provide with a so called minimal installation media</li>
    <li>configuring the EGroupware Community Edition repository and adding additional repositories
        to the Linux system of your choice</li>
    <li>an update / install with the shell command installer of your distribution</li>
    <li>if possible and wanted a differing configuration from the standard installation defaults</li>
</ul>


<a id="K2"><h3>What do I need to backup, if I have a already running EGroupware Installation</h3></a>

<p>
Before you begin to update an already in use EGroupware installation, you should
do a backup of the following:
</p>

<ul>
    <li>the EGroupware database content</li>
    <li>the content of the directories “files” and “backup” 
        located on the server filesystem</li>
</ul>

<p>
The easiest way to do a database backup is with an administrator privileged
account in EGroupware in the modul “Admin” - 
“DB backup and restore”. The same function you will find in the 
EGroupware setup panel.
The database export will be stored on your server filesystem in the directory
you have defined in the setup under the panel 
“edit current configuration”
(/&lt;full path to the backup directory&gt;/backup/).
You will find there also the path of the file directory you should backup.
They are called:
</p>

<ul>
    <li>“full path for users and group files”</li>
    <li>“full path to the backup directory”</li>
</ul>

<p>
The default directory of the above files and backup directories is:
/var/lib/egroupware/ 
</p>

<p>
After the installation you will need to restore and migrate the saved database
backup using EGroupware setup. You may need to add/change your egroupware 
database password in /var/lib/egroupware/header.inc.php. The variables you need to
change are: db_user and db_pass. 
</p>

<a id="K3"><h3>Installation</h3></a>

<p>
For any Linux distribution the installation steps has to be done as user 
<em> root </em> and with root rights in a terminal session.
</p>

<p>
Please consider that your network and firewall on your server is configured to allow 
ports http/80, https/443 traffic.
</p>

<p>
Help on commands used through the installation process is always available on 
your system in kind of the manual pages - <em> man commandname </em> -, by 
entering the command with option <em> -h </em> or <em> --help </em> or 
entering the command without any options, which show usually a brief 
usage info of the command. 
</p>

<p>
<em>back to <a href="#I">Content</a></em>
</p>


<!--
********************************************************************************
RedHat und CentOS
********************************************************************************
-->
<a id="K4"><h4>RedHat and CentOS</h4></a>

<table border="1">
<tbody><tr>
<td>Installer command: </td>
<td> yum (rpm)</td>
</tr>
</tbody></table>

<p>
Attention should be paid to SE-Linux on RedHat and CentOS:
</p>

<p>
SE-Linux enforced may lead to problems accessing file paths for the webserver
and the database server that needs to be accessable by EGroupware. The EGroupware
install process tries to enable the used default file paths for SE-Linux but
it does no harm to disable SE-Linux during the installation process.
To disable SE-Linux set in file /etc/selinux/config the variable from 
SELINUX=enforcing to SELINUX=disabled. To activate that change a reboot of your
Linux system is necessary.
</p>

<p>
Information how SE-Linux works and how to configure it after installation of
EGroupware can be found at:
<a href="http://wiki.centos.org/HowTos/SELinux" target="_blank">
http://wiki.centos.org/HowTos/SELinux</a>
</p>

<p>
<em>Step 1:</em>
</p>

<p>
Setup the needed PHP IUS repositories for a PHP 5.4 installation.
</p>

<p>
NOTE: CentOS7 and RedHat 7 contain already a PHP 5.4 Version; only for the
PHP mcrypt extension it is necessary to add and install the epel-release 
repository.
</p>

<pre>wget http://dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-2.noarch.rpm
rpm -ivh epel-release-7-2.noarch.rpm
</pre>

<p>
Switch to the root home directory:
</p>

<pre>cd /root
</pre>

<p>
Download with wget the installation rpm files:
(Consider: if CentOS was installed from minimal install media you must install wget)
</p>

<pre>yum install wget
</pre>

<p>
For 32 Bit systems and RHEL5 / CentOS5 version:
</p>

<pre>wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/5/i386/ius-release-1.0-11.ius.el5.noarch.rpm
wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/5/i386/epel-release-5-4.noarch.rpm
wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/5/i386/yum-plugin-replace-0.2.6-1.ius.el5.noarch.rpm
</pre>

<p>
For 32 Bit systems and RHEL6 / CentOS6 version:
</p>

<pre>wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/i386/ius-release-1.0-11.ius.el6.noarch.rpm
wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/i386/epel-release-6-5.noarch.rpm
wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/i386/yum-plugin-replace-0.2.6-1.ius.el6.noarch.rpm
</pre>

<p>
For 64 Bit systems and RHEL5 / CentOS5 version:
</p>

<pre>wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/5/x86_64/ius-release-1.0-11.ius.el5.noarch.rpm
wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/5/x86_64/epel-release-5-4.noarch.rpm
wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/5/x86_64/yum-plugin-replace-0.2.6-1.ius.el5.noarch.rpm
</pre>

<p>
For 64 Bit systems and RHEL6 / CentOS6 version:
</p>

<pre>wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/x86_64/ius-release-1.0-11.ius.el6.noarch.rpm
wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/x86_64/epel-release-6-5.noarch.rpm
wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/x86_64/yum-plugin-replace-0.2.6-1.ius.el6.noarch.rpm
</pre>

<p>
If your download fails, please check on the web page whether a newer version is
supplied.
</p>

<p>
<a href="http://dl.iuscommunity.org/pub/ius/stable/Redhat/5/i386/" target="_blank">
http://dl.iuscommunity.org/pub/ius/stable/Redhat/5/i386/</a><br>
<a href="http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/i386/" target="_blank">
http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/i386/</a><br>
<a href="http://dl.iuscommunity.org/pub/ius/stable/Redhat/5/x86_64/" target="_blank">
http://dl.iuscommunity.org/pub/ius/stable/Redhat/5/x86_64/</a><br>
<a href="http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/x86_64/" target="_blank">
http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/x86_64/</a><br>
</p>

<p>
After the successful download of the rpm files in the /root/ directory, install the
repositories as follows:
</p>

<pre>rpm -i epel-release*.rpm
rpm -i ius-release*.rpm
rpm -i yum-plugin*
</pre>

<p>
Check whether a php version is already installed on your server with:
</p>

<pre>php -v
</pre>

<p>
As a result the php version is returned or the message: not found
</p>

<p>
Is a php-version installed, replace it with the php54 IUS version:
</p>

<pre>yum replace php --replace-with php54
</pre>

<p>
If php isn't installed install it with:
</p>

<pre>yum install php54
</pre>

<p>
After the successful installation of php, set for php the timezone of your region.
Find file php.ini in directory /etc:
</p>

<pre>find /etc -name php.ini
</pre>

<p>
Edit file php.ini and add variable <em>date.timezone</em> for your 
region like:
</p>

<pre>date.timezone = Europe/London
</pre>

<p>
Further timezone defnitions are listed on the web pages:
<a href="http://php.net/date.timezone" target="_blank">
http://php.net/date.timezone</a> and 
<a href="http://de2.php.net/manual/de/timezones.php" target="_blank">
http://de2.php.net/manual/de/timezones.php</a><br>
</p>

<p>
<em>Step 2:</em>
</p>

<p>
Now install EGroupware:
</p>

<p>
In your Webbrowser go to following Website:
<a href="http://software.opensuse.org/download.html?project=server%3AeGroupWare&amp;package=egroupware-epl" target="_blank">
RPM packages from openSUSE buildservice</a><br>
</p>

<p>
Choose the Icon of your Linux Distribution and execute the described installation
instructions. Please note: import the release.key before you install egroupware.
</p>

<p>
Note: Due to the defined package dependencies also
database, webserver and php software will be installed with egroupware
unless they are not already installed on the system.
After the softwarepackages are installed as far as possible an automated
egroupware setup takes place.
</p>

<p>
After successful installation the EGroupware login credentials are written at the
end of the file /root/egroupware-epl-install.log.
</p>

<p>
If errors occur during the installation you will find hints and error descriptions
in /root/egroupware-epl-install.log and in logfiles located in directory /var/log/.
</p>

<p>
According to your requirements and the amount of users using your installation 
the mysql database system and php may need adjustments. Details are specified in 
chapter <a href="#K8">MySQL and PHP adjustments</a>.
</p>

<p>
<em>back to <a href="#I">Content</a></em>
</p>


<!--
********************************************************************************
SUSE SLES und openSUSE
********************************************************************************
-->
<a id="K5"><h4>SuSE (SLES and OpenSuSE)</h4></a>

<table border="1">
<tbody><tr>
<td>Installer command: </td>
<td> zypper </td>
</tr>
</tbody></table>

<p>
</p><h4>Installation on OpenSUSE</h4>
<p></p>

<p>
<em>EGroupware installation:</em>
</p>

<p>
In your Webbrowser go to following Website:
<a href="http://software.opensuse.org/download.html?project=server%3AeGroupWare&amp;package=egroupware-epl" target="_blank">
RPM packages from openSUSE buildservice</a><br>
</p>

<p>
Choose the Icon of your Linux Distribution and execute the described installation
instructions. Please note: import the release.key before you install egroupware.
</p>

<p>
Note: Due to the defined package dependencies also
database, webserver and php software will be installed with egroupware
unless they are not already installed on the system.
After the softwarepackages are installed as far as possible an automated
egroupware setup takes place.
</p>

<p>
Set for php the timezone of your region. 
Find file php.ini in directory /etc
</p>

<pre>find /etc -name php.ini
</pre>

<p>
Edit file php.ini and add the variable <em>date.timezone</em> for your 
region like:
</p>

<pre>date.timezone = Europe/London
</pre>

<p>
Further timezone defnitions are listed on the web pages:
<a href="http://php.net/date.timezone" target="_blank">
http://php.net/date.timezone</a> and 
<a href="http://de2.php.net/manual/de/timezones.php" target="_blank">
http://de2.php.net/manual/de/timezones.php</a><br>
</p>

<p>
After successful installation the EGroupware login credentials are written at the
end of the file /root/egroupware-epl-install.log.
</p>

<p>
If errors occur during the installation you will find hints and error descriptions
in /root/egroupware-epl-install.log and in logfiles located in directory /var/log/.
</p>

<p>
According to your requirements and the amount of users using your installation 
the mysql database system and php may need adjustments. Details are specified in 
chapter <a href="#K8">MySQL and PHP adjustments</a>.
</p>

<p>
</p><h4>Installation on SLES</h4>
<p></p>

<p>
<em>EGroupware installation:</em>
</p>

<p>
In your Webbrowser go to following Website:
<a href="http://software.opensuse.org/download.html?project=server%3AeGroupWare&amp;package=egroupware-epl" target="_blank">
RPM packages from openSUSE buildservice</a><br>
</p>

<p>
Choose the Icon of your Linux Distribution and execute the described installation
instructions. Please note: import the release.key before you install egroupware.
</p>

<p>
Note: Due to the defined package dependencies also
database, webserver and php software will be installed with egroupware
unless they are not already installed on the system.
After the softwarepackages are installed as far as possible an automated
egroupware setup takes place.
</p>

<p>
If problems occur with the SLES 11 SP2 or SLES 11 SP3 php 5.3 version add with yast following repository:
</p>

<pre>http://download.opensuse.org/repositories/server:/php/SLE_11_SP2/
or:
http://download.opensuse.org/repositories/server:/php/SLE_11_SP3/
</pre>

<p>
Now a php 5.4 version can be installed that works with EGroupware.
</p>

<p>
Should after installing php from the openSuSE repository apache2 not start
or if you do a php -v version check the message:<br>
libc-client.so.2006c1_suse not found<br>
appear, a newer libc-client library was installed as expected by
php-imap. Please correct as follows:
</p>

<pre>a2enmod php5
cd /usr/lib64
ls -l libc-client.so*

set a softlink pointing from new to the old version:

ln -s libc-client.so.2007e_suse libc-client.so.2006c1_suse
</pre>

<p>
Set for php the timezone for your region. 
Find file php.ini in directory /etc
</p>

<pre>find /etc -name php.ini
</pre>

<p>
Edit file php.ini and add the variable <em>date.timezone</em> for your 
region like:
</p>

<pre>date.timezone = Europe/London
</pre>

<p>
Further timezone defnitions are listed on the web pages:
<a href="http://php.net/date.timezone" target="_blank">
http://php.net/date.timezone</a> and 
<a href="http://de2.php.net/manual/de/timezones.php" target="_blank">
http://de2.php.net/manual/de/timezones.php</a><br>
</p>

<p>
After successful installation the EGroupware login credentials are written at the
end of the file /root/egroupware-epl-install.log.
</p>

<p>
If errors occur during the installation you will find hints and error descriptions
in /root/egroupware-epl-install.log and in logfiles located in directory /var/log/.
</p>

<p>
According to your requirements and the amount of users using your installation 
the mysql database system and php may need adjustments. Details are specified in 
chapter <a href="#K8">MySQL and PHP adjustments</a>.
</p>

<p>
<em>back to <a href="#I">Content</a></em>
</p>

<!--
********************************************************************************
Debian
********************************************************************************
-->

<a id="K6"><h4>Debian</h4></a>

<table border="1">
<tbody><tr>
<td>Installer command: </td>
<td> apt-get and aptitude </td>
</tr>
</tbody></table>

<p>
<em>EGroupware installation:</em>
</p>

<p>
In your Webbrowser go to following Website:
<a href="http://software.opensuse.org/download.html?project=server%3AeGroupWare&amp;package=egroupware-epl" target="_blank">
RPM packages from openSUSE buildservice</a><br>
</p>

<p>
Choose the Icon of your Linux Distribution and execute the described installation
instructions. Please note: import the release.key before you install egroupware.
</p>

<p>
During the installation you will be prompted to enter user and passwords for 
the mysql server etc.; If you have already installed mysql-server with a given
mysql root password, you need to enter the given password if you are prompted to
enter the mysql root password.
</p>

<p>
Set for php the timezone for your region. 
Find file php.ini in directory /etc
</p>

<pre>find /etc -name php.ini
</pre>

<p>
Edit file php.ini and add the variable <em>date.timezone</em> for your 
region like:
</p>

<pre>date.timezone = Europe/London
</pre>

<p>
Further timezone defnitions are listed on the web pages:
<a href="http://php.net/date.timezone" target="_blank">
http://php.net/date.timezone</a> and 
<a href="http://de2.php.net/manual/de/timezones.php" target="_blank">
http://de2.php.net/manual/de/timezones.php</a><br>
</p>

<p>
After successful installation the EGroupware login credentials are written at the
end of the file /root/egroupware-epl-install.log.
</p>

<p>
If errors occur during the installation you will find hints and error descriptions
in /root/egroupware-epl-install.log and in logfiles located in directory /var/log/.
</p>

<p>
According to your requirements and the amount of users using your installation 
the mysql database system and php may need adjustments. Details are specified in 
chapter <a href="#K8">MySQL and PHP adjustments</a>.
</p>

<p>
<em>back to <a href="#I">Content</a></em>
</p>

<!--
********************************************************************************
Ubuntu
********************************************************************************
-->

<a id="K7"><h4>Ubuntu</h4></a>

<table border="1">
<tbody><tr>
<td>Installer command: </td>
<td> apt-get und aptitude </td>
</tr>
</tbody></table>

<p>
<em>EGroupware installation:</em>
</p>

<p>
In your Webbrowser go to following Website:
<a href="http://software.opensuse.org/download.html?project=server%3AeGroupWare&amp;package=egroupware-epl" target="_blank">
RPM packages from openSUSE buildservice</a><br>
</p>

<p>
Choose the Icon of your Linux Distribution and execute the described installation
instructions. Please note: import the release.key before you install egroupware.
</p>

<p>
During the installation you will be prompted to enter user and passwords for 
the mysql server etc.; If you have already installed mysql-server with a given
mysql root password, you need to enter the given password if you are prompted to
enter the mysql root password.
</p>

<p>
Set for php the timezone for your region. 
Find file php.ini in directory /etc
</p>

<pre>find /etc -name php.ini
</pre>

<p>
Edit file php.ini and add the variable <em>date.timezone</em> for your 
region like:
</p>

<pre>date.timezone = Europe/London
</pre>

<p>
Further timezone defnitions are listed on the web pages:
<a href="http://php.net/date.timezone" target="_blank">
http://php.net/date.timezone</a> and 
<a href="http://de2.php.net/manual/de/timezones.php" target="_blank">
http://de2.php.net/manual/de/timezones.php</a><br>
</p>

<p>
After successful installation the EGroupware login credentials are written at the
end of the file /root/egroupware-epl-install.log.
</p>

<p>
If errors occur during the installation you will find hints and error descriptions
in /root/egroupware-epl-install.log and in logfiles located in directory /var/log/.
</p>

<p>
According to your requirements and the amount of users using your installation 
the mysql database system and php may need adjustments. Details are specified in 
chapter <a href="#K8">MySQL and PHP adjustments</a>.
</p>

<p>
<em>back to <a href="#I">Content</a></em>
</p>

<a id="K8"><h3>MySQL and PHP adjustments</h3></a>

<p>
Example Configurations for MySQL respectively Maria DB can be found under the directory
/usr/share of your server. Those can be copied as my.cnf for MySQL or server.cnf
for Maria DB to directory /etc. To find them enter:
</p>

<pre>find /usr/share -name my\*.cnf
</pre>

<p>
We recommend the my-huge.cnf which should fit for most customers. Replace the
my.cnf / server.cnf you find in /etc with the my-huge.cnf file:
</p>

<pre>e.g.
find /etc -name \*.cnf

cp /usr/share/doc/MariaDB-server-5.5.23/my-huge.cnf /etc/mariadb/server.cnf

or

cp /usr/share/mysql/my-huge.cnf /etc/my.cnf
</pre>

<p>
If you don't connect from other servers or systems to the MySQL database over the
network, you should uncomment the variable <em>#skip-networking</em> for security
reasons. If you don't use a mysql cluster environment, comment <em>log_bin</em>
or set al least <em>expire_logs_days = 5</em>, to avoid a large amount of mysql 
binary logs in /var/lib/mysql directory. After making adjustment in my.cnf a
mysql server restart is required (e.g. /etc/init.d/mysqld restart).
</p>

<p>
For php some more adjustments may be done in the /etc directory tree in php.ini 
and the egroupware.conf like already discussed in the section time zone settings 
during the install. Following values listed below maybe changed mostly increased.
If in doubt, try some values until you are satisfied with the result. After changes
in those files, the apache webserver must be restartet or reloaded to take effect.
</p>

<pre>php_value max_execution_time 90
php_value memory_limit 128M
php_value session.gc_maxlifetime 14400
php_value upload_max_filesize 64M
php_value post_max_size 65M
</pre>

<p>
The two values you mostly adjust are:
</p> 

<p>
<em>php_value upload_max_filesize</em> will determine the size of files users will
be able to upload in filemanager or links.
</p>

<p>
<em>php_value session.gc_maxlifetime</em> determine the time in seconds of 
inactivity before a user session will be terminated.
</p>

<p>
<em>back to <a href="#I">Content</a></em>
</p>

<a id="K9"><h3>Setup SSL (https) access to your EGroupware</h3></a>

<p>
If you are accessing your EGroupware from the internet, it should be only done 
encrypted via ssl - https. Port 80 should be disabled and port 443 as default 
enabled in the web server and as well in your firewall.
</p>

<p>
Is the apache module mod_ssl installed a basic so called root server certificate
is put in /etc/pki. Most or all of the browsers don't accept this by default.
You can manually accept it after entering the URL and a secure https session will
be established. If your staff accept this behaviour you might be done, but most of them
will be annoyed. In this case you need to buy a SSL or SSL wildcard certificate
for your domain and install it.
</p>

<p>
For the purchase of such a certificate, you need a so called certificate request
created on your web server.
</p>

<p>
Assumed your company is called IT-perfect Ltd. and is located in Cardiff, Wales
and the domain is it-perfect.co.uk.
The request is generated on your EGroupware server as follows:
</p>

<p>
Single domain SSL (your EGroupware URL is: https://egroupware.it-perfect.co.uk/egroupware):
</p>

<pre>openssl req -new -newkey rsa:2048 -nodes -sha256 -out egroupware_it-perfect_co_uk.csr \
-keyout egroupware_it-perfect_co_uk.key \
-subj "/C=UK/ST=Wales/L=Cardiff/O=IT-perfect Ltd./CN=egroupware.it-perfect.co.uk"
</pre>

<p>
Wildcard SSL:
</p>

<pre>openssl req -new -newkey rsa:2048 -nodes -sha256 -out star_it-perfect_co_uk.csr \
-keyout star_it-perfect_co_uk.key \
-subj "/C=UK/ST=Wales/L=Cardiff/O=IT-perfect Ltd./CN=*.it-perfect.co.uk"
</pre>

<p>
The content of file egroupware_it-perfect_co_uk.csr or star_it-perfect_co_uk.csr
needs to be copied during your purchase in the field where to paste the certficate
request.
</p>

<p>
After your identity and/or domain was validated and the purchase is made you will 
get your certificate file and a so called intermediate or root certificate (CA).
Those files with the ending of .crt or .pem needs to be copied where you have the
.csr and .key file generated in the previous steps. Then you need to create the
.pem file for your web server apache from the .key and .crt file as follows:
</p>

<pre>cat star_it-perfect_co_uk.key star_it-perfect_co_uk.crt &gt;&gt; star_it-perfect_de.pem
or
cat egroupware_it-perfect_co_uk.key egroupware_it-perfect_co_uk.crt &gt;&gt; egroupware_it-perfect_de.pem
</pre>

<p>
Now only your web server apache needs to know where to find your certificate files.
Edit /etc/httpd/conf.d/ssl_conf and add the full path to your certificate files e.g:
</p>

<pre>SSLCertificateFile /&lt;your directory path&gt;/egroupware_it-perfect_de.pem
# here the place for the intermediate / root certificate of your certificate provider 
SSLCertificateChainFile /&lt;your directory path&gt;/CA.crt
</pre>

<p>
After a restart/reload of your webserver the browser should now show a valid 
certificate of your certificate provider while accessing your EGroupware URL. 
</p>

<p>
<em>back to <a href="#I">Content</a></em>
</p>

<a id="K10"><h3>Keeping your Installation up to date</h3></a>

<p>
It is good practice to update your system regularly with patches and security fixes.
We recommend to do it once per week.
</p>

<p>
RedHat and CentOS:
</p>

<p>
Manual update:
</p>

<pre>yum update
</pre>

<p>
Automatic update:
</p>
<p>
The software packet yum-updatesd or yum-cron needs to be installed.
</p>

<p>
In file /etc/yum/yum-updatesd.conf change <em>do_update=no</em> to <em>do_update=yes</em>.
Then restart yum-updatesd: service yum-updatesd restart or /etc/init.d/yum-updatesd restart.
</p>

<p>
You'll find a description of yum-cron on:
<a href="http://man7.org/linux/man-pages/man8/yum-cron.8.html" target="_blank">
http://man7.org/linux/man-pages/man8/yum-cron.8.html</a>
</p>

<p>
SuSE:
</p>

<p>
Manual update:
</p>

<pre>zypper update
</pre>

<p>
Automatic update:
Enter Yast; there is a menu item called <em>online update configuration</em>
where you can configure your system update behaviour.
</p>

<p>
Debian and Ubuntu:
</p>

<p>
Manual update:
</p>

<pre>aptitude update; aptitude safe-upgrade;
</pre>

<p>
Automatic update:
Using a cron script or cron-apt; have a look at:
<a href="https://help.ubuntu.com/community/AutomaticSecurityUpdates" target="_blank">
https://help.ubuntu.com/community/AutomaticSecurityUpdates</a> 
or
<a href="https://help.ubuntu.com/community/AutoWeeklyUpdateHowTo" target="_blank">
https://help.ubuntu.com/community/AutoWeeklyUpdateHowTo</a> 
</p>

<hr>

<p>
<em>back to <a href="#I">Content</a></em>
</p>
