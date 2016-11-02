<a id="I"><h3>Content</h3></a>

<ul>
  <li><a href="#K1">Short Overview</a></li>
  <li><a href="#K2">The Stylite AG Download Server</a></li>
  <li><a href="#K3">What do I need to backup, if I have a already running EGroupware Installation</a></li>
  <li><a href="#K4">The EGroupware EPL Installation using the Stylite Repository</a></li>
  <ul>
  <li><a href="#K5">RedHat and CentOS</a></li>
  <li><a href="#K6">SuSE (SLES and OpenSuSE)</a></li>
  <li><a href="#K7">Debian</a></li>
  <li><a href="#K8">Ubuntu</a></li>
  </ul>
  <li><a href="#K9">The Post-Install Script</a></li>
  <li><a href="#K10">Embed Samba/CIFS Shares into EGroupware Filemanager</a></li>
  <li><a href="#K11">MySQL and PHP adjustments</a></li>
  <li><a href="#K12">Setup SSL (https) access to your EGroupware</a></li>
  <li><a href="#K13">Keeping your Installation up to date</a></li>
  <li><a href="#K14">Activate License</a></li>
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
    <li>activate license for Stylite EGroupware EPL Version 14</li>
</ul>

<p>
With the provision of the Stylite AG repository for various Linux distributions
on the Stylite AG download server the installation process is simplyfied and
reduced to following steps:
</p>

<ul>
    <li>providing a Linux Server - now a minimal installation is sufficient, which
        most distributions provide with a so called minimal installation media</li>
    <li>configuring the Stylite AG repository and adding additional repositories
        to the Linux system of your choice</li>
    <li>an update / install with the shell command installer of your distribution; all additional 
	    dependend software packages will be installed too</li>
    <li>if possible and wanted a differing configuration from the standard installation defaults</li>
</ul>

<p>
The Stylite AG Support will be available to support you on installations that differ from the
here described standard installation. Please contact us.
</p>

<a id="K2"><h3>The Stylite AG Download Server</h3></a>

<p>
With the purchase of the EGroupware EPL product the login credentials to the
Stylite AG download server were provided to you labeled with
“EPL Software Repository” access.
After successful log in, you will find the available repository packets under:
<a href="http://download.stylite.de/repos/stylite-epl/" target="_blank">
http://download.stylite.de/repos/stylite-epl/</a>.
</p>

<p>
Check here whether a packet repository for your Linux distribution is available.
We work hard to have a packet repository available within 1-2 weeks after a Linux 
distribution issued a new release.
</p>


<a id="K3"><h3>What do I need to backup, if I have a already running EGroupware Installation</h3></a>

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

<a id="K4"><h3>The EGroupware EPL Installation using the Stylite Repository</h3></a>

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

<a id="K5"><h4>RedHat and CentOS</h4></a>

<table border="1">
<tbody><tr>
<td>Installer command: </td>
<td> yum (rpm)</td>
</tr>
</tbody></table>

<p>
Available versions:
</p>

<table border="1">
<tbody>
<tr>
<td> For all RedHat und CentOS 6.x :</td>
<td>RHEL_6 </td>
</tr>
<tr>
<td> For all RedHat und CentOS 7.x :</td>
<td>RHEL_7 </td>
</tr>
</tbody>
</table>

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
<em>Please note:</em> for CentOS7 and RedHat 7 the installation differ from
the 2. step on from the Centos 5/6 and RedHat 5/6. In RedHat7 / CentOS7 the
services startup has changed from SysVinit to SystemD. To make yourself familiar
with SystemD have a look at:
<a href="https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/System_Administrators_Guide/chap-Managing_Services_with_systemd.html" target="_blank">
https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/System_Administrators_Guide/chap-Managing_Services_with_systemd.html</a>
</p>

<p>
<em>Step 1 - all versions:</em>
</p>

<p>
Setup the Stylite EGroupware repository.
</p>

<p>
Switch to directory /etc/yum.repos.d/
</p>

<pre>cd /etc/yum.repos.d/
</pre>

<p>
Create file stylite-epl.repo
</p>

<pre>vi stylite-epl.repo
</pre>

<p>
 with following content: 
</p>

<pre>[stylite-epl]
name=Stylite EGroupware EPL (RHEL_VERSION)
type=rpm-md
baseurl=http://USER:PASWORD@download.stylite.de/repos/stylite-epl/VERSION/
gpgkey=http://USER:PASSWORD@download.stylite.de/repos/stylite-epl/VERSION/repodata/repomd.xml.key
gpgcheck=1
enabled=1
</pre>

<p>
Replace USER and PASSWORD with your download login credentials and VERSION with 
your RedHat, CentOS version, e.g:
</p>

<pre>[stylite-epl]
name=Stylite EGroupware EPL (RHEL_7)
type=rpm-md
baseurl=http://peter:secret@download.stylite.de/repos/stylite-epl/RHEL_7/
gpgkey=http://peter:secret@download.stylite.de/repos/stylite-epl/RHEL_7/repodata/repomd.xml.key
gpgcheck=1
enabled=1
</pre>

<p>
Save the file.
</p>

<p>
<em>Step 2 - Installation RedHat6 - CentOS6:</em>
</p>

<p>
Installation of the IUS repositories:
</p>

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
For 32 Bit systems and RHEL6 / CentOS6 version:
</p>

<pre>wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/i386/ius-release-1.0-14.ius.el6.noarch.rpm
wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/i386/epel-release-6-5.noarch.rpm
wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/i386/yum-plugin-replace-0.2.7-1.ius.el6.noarch.rpm
</pre>

<p>
For 64 Bit systems and RHEL6 / CentOS6 version:
</p>

<pre>wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/x86_64/ius-release-1.0-14.ius.el6.noarch.rpm
wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/x86_64/epel-release-6-5.noarch.rpm
wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/x86_64/yum-plugin-replace-0.2.7-1.ius.el6.noarch.rpm
</pre>

<p>
If your download fails, please check on the web page whether a newer version is
supplied.
</p>

<p>
<a href="http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/i386/" target="_blank">
http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/i386/</a><br>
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
<em>Step 2 - Installation RedHat7 - CentOS7:</em>
</p>

<p>
Installation of the epel-release repository from the Fedora-Projekt:
</p>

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

<pre>wget http://dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-8.noarch.rpm
</pre>


<p>
If your download fails, please check on the web page whether a newer version is
supplied.
</p>

<p>
<a href="http://dl.fedoraproject.org/pub/epel/7/x86_64/e/" target="_blank">
http://dl.fedoraproject.org/pub/epel/7/x86_64/e/</a><br>
</p>

<p>
After the successful download of the rpm file in the /root/ directory, install 
the repository as follows:
</p>

<pre>rpm -ivh epel-release-7-8.noarch.rpm
</pre>

<p>
<em>Step 3 - Installation RedHat6 - CentOS6:</em>
</p>

<p>
Now the EGroupware software with the needed and dependend software
will be installed.
Set your language variable for the installation first:
</p>

<pre>export LANG=en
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

<pre>yum replace php --replace-with php70u
</pre>

<p>
If php isn't installed install it with:
</p>

<pre>yum install php70u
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
Now install mysql-server, necessary php extensions and EGroupware with the 
commands below in given order:
</p>

<pre>yum install mysql-server
yum install php70u-pecl-apc
yum install php70u-ldap
yum install egroupware-epl
</pre>

<p>
<em>Step 3 - Installation RedHat7 - CentOS7:</em>
</p>

<p>
Now the EGroupware software with the needed and dependend software
will be installed.
Set your language variable for the installation first:
</p>

<pre>export LANG=en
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
Is php already installed, set for php the timezone of your region.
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
If no php version is installed, set <em>date.timezone</em> after the successful 
installation of EGroupware as described above.
</p>

<p>
To activate the timezone settings a webserver restart is necessary.
</p>

<pre>systemctl restart httpd
</pre>

<p>
Install now MySQL server and EGroupware in the given order (PHP, Pear, Pecl and
the web server will be installed per defined dependencies with EGroupware):
</p>

<pre>yum install mariadb-server
systemctl start mariadb
yum install egroupware-epl
yum install mod_ssl
yum install php-pecl-apcu
yum install php-pecl-zendopcache
yum install php-pecl-smbcw
yum install php-ldap
systemctl restart httpd
</pre>

<p>
To reach your EGroupware via your browser set ports 80/443 in your firewall
according to your network setup.
</p>

<p>
e.g:
</p>

<pre>firewall-cmd --zone=dmz --add-port=80/tcp --permanent
firewall-cmd --zone=public --add-port=80/tcp --permanent
firewall-cmd --zone=dmz --add-port=443/tcp --permanent
firewall-cmd --zone=public --add-port=443/tcp --permanent
firewall-cmd --reload
</pre>

<p>
To set the services start at boot time, you must enable them as follows:
</p>

<pre>systemctl enable mariadb
systemctl enable httpd
</pre>

<p>
<em>All versions</em>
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
chapter <a href="#K11">MySQL and PHP adjustments</a>.
</p>

<p>
<em>back to <a href="#I">Content</a></em>
</p>


<!--
********************************************************************************
SUSE SLES und openSUSE
********************************************************************************
-->

<a id="K6"><h4>SuSE (SLES and OpenSuSE)</h4></a>

<table border="1">
<tbody><tr>
<td>Installer command: </td>
<td> zypper </td>
</tr>
</tbody></table>

<p>
Available versions:
</p>

<table border="1">
<tbody>
<tr>
<td> For OpenSuSE 13.1 :</td>
<td>openSUSE_13.1 </td>
</tr>
<tr>
<td> For OpenSuSE 13.2 :</td>
<td>openSUSE_13.2 </td>
</tr>
<tr>
<td> For SLES 12 :</td>
<td>SLE_12 </td>
</tr>
</tbody>
</table>

<p>
</p><h4>Installation OpenSUSE</h4>
<p></p>

<p>
<em>Step 1:</em>
</p>

<p>
Setup the needed Stylite repository.
</p>

<p>
Switch to directory /etc/zypp/repos.d/
</p>

<pre>cd /etc/zypp/repos.d/
</pre>

<p>
Create file stylite-epl.repo
</p>

<pre>vi stylite-epl.repo
</pre>

<p>
with following content: 
</p>

<pre>[stylite-epl]
name=Stylite EGroupware EPL (openSUSE VERSION)
type=rpm-md
baseurl=http://USER:PASWORD@download.stylite.de/repos/stylite-epl/VERSION/
gpgkey=http://USER:PASSWORD@download.stylite.de/repos/stylite-epl/VERSION/repodata/repomd.xml.key
gpgcheck=1
enabled=1
autorefresh=1
</pre>

<p>
Replace USER and PASSWORD with your download login credentials and VERSION with 
your openSUSE version, e.g:
</p>

<pre>[stylite-epl]
name=Stylite EGroupware EPL (openSUSE 13.2)
type=rpm-md
baseurl=http://peter:secret@download.stylite.de/repos/stylite-epl/openSUSE_13.2/
gpgkey=http://peter:secret@download.stylite.de/repos/stylite-epl/openSUSE_13.2/repodata/repomd.xml.key
gpgcheck=1
enabled=1
autorefresh=1
</pre>

<p>
Save the file.
</p>

<p>
<em>Step 2:</em>
</p>

<p>
Installation of MySQL and EGroupware
</p>

<p>
Set your language variable for the installation first:
</p>

<pre>export LANG=en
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
Is a php version installed, set for php the timezone of your region. 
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
If no php version is installed, set <em>date.timezone</em> after the successful 
installation of EGroupware as described above.
</p>

<p>
Now install mariadb server and EGroupware with following command:
</p>

<pre>zypper install mariadb egroupware-epl
</pre>

<p>
<em>All versions</em>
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
chapter <a href="#K11">MySQL and PHP adjustments</a>.
</p>

<p>
</p><h4>Installation SLES</h4>
<p></p>

<p>
<em>Step 1:</em>
</p>

<p>
Setup the needed Stylite repository.
</p>

<p>
Switch to directory /etc/zypp/repos.d/
</p>

<pre>cd /etc/zypp/repos.d/
</pre>

<p>
Create file stylite-epl.repo
</p>

<pre>vi stylite-epl.repo
</pre>

<p>
with following content:
</p>

<pre>[stylite-epl]
name=Stylite EGroupware EPL (SLE VERSION)
type=rpm-md
baseurl=http://USER:PASWORD@download.stylite.de/repos/stylite-epl/VERSION/
gpgkey=http://USER:PASSWORD@download.stylite.de/repos/stylite-epl/VERSION/repodata/repomd.xml.key
gpgcheck=1
enabled=1
autorefresh=1
</pre>

<p>
Replace USER and PASSWORD with your download login credentials and VERSION with 
your SLE version, e.g:
</p>

<pre>[stylite-epl]
name=Stylite EGroupware EPL (SLE 12)
type=rpm-md
baseurl=http://peter:secret@download.stylite.de/repos/stylite-epl/SLE_12/
gpgkey=http://peter:secret@download.stylite.de/repos/stylite-epl/SLE_12/repodata/repomd.xml.key
gpgcheck=1
enabled=1
autorefresh=1
</pre>

<p>
Save the file.
</p>

<p>
<em>Step 2:</em>
</p>

<p>
Installation of MySQL and EGroupware
</p>

<p>
Set your language variable for the installation first:
</p>

<pre>export LANG=en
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
Is a php-version installed, set for php the timezone for your region. 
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
If no php version is installed, set <em>date.timezone</em> after the successful 
installation of EGroupware as described above.
</p>

<p>
Now install mysql and EGroupware with following command:
</p>

<pre>zypper install php54 mysql egroupware-epl
</pre>


<p>
<em>All versions</em>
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
chapter <a href="#K11">MySQL and PHP adjustments</a>.
</p>


<p>
<em>back to <a href="#I">Content</a></em>
</p>

<!--
********************************************************************************
Debian
********************************************************************************
-->

<a id="K7"><h4>Debian</h4></a>

<table border="1">
<tbody><tr>
<td>Installer command: </td>
<td> apt-get and aptitude </td>
</tr>
</tbody></table>

<p>
Available versions:
</p>

<table border="1">
<tbody>
<tr>
<td> For Debian 7 (Wheezy) :</td>
<td> Debian_7.0 </td>
</tr>
<tr>
<td> For Debian 8 (Jessi) :</td>
<td> Debian_8.0 </td>
</tr>
</tbody>
</table>

<p>
<em>Step 1:</em>
</p>

<p>
Setup the needed Stylite repository.
</p>

<p>
Switch to directory /etc/apt/sources.list.d
</p>

<pre>cd /etc/apt/sources.list.d/
</pre>

<p>
Create file stylite-epl.sources.list
</p>

<pre>vi stylite-epl.sources.list
</pre>

<p>
with following content:
</p>

<pre># Stylite EPL repository
deb http://USER:PASSWORD@download.stylite.de/repos/stylite-epl/VERSION/ ./
</pre>

<p>
Replace USER and PASSWORD with your download login credentials and VERSION with 
your Debian version, e.g:
</p>

<pre># Stylite EPL repository
deb http://peter:secret@download.stylite.de/repos/stylite-epl/Debian_8.0/ ./
</pre>

<p>
Save the file.
</p>

<p>
<em>Step 2:</em>
</p>

<p>
Import the download PGP keys with following command
(replace USER and PASSWORD with your download login credentials):
</p>

<pre>wget -O - http://USER:PASSWORD@download.stylite.de/build%40stylite.de | apt-key add -
</pre>

<p>
<em>Step 3:</em>
</p>

<p>
Update aptitude with:
</p>

<pre>aptitude update
</pre>

<p>
Install the database server, web server and the EGroupware software with:
</p>

<pre>aptitude install mysql-server egroupware-epl apache2-mpm-prefork
</pre>

<p>
During the installation you will be prompted to enter user and passwords for 
the mysql server etc.; If you have already installed mysql-server with a given
mysql root password, you need to enter the given password if you are prompted to
enter the mysql root password.
</p>

<p>
<em>All versions</em>
</p>

<p>
After successful installation the EGroupware login credentials are written at the
end of the file /root/egroupware-epl-install.log.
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
If errors occur during the installation you will find hints and error descriptions
in /root/egroupware-epl-install.log and in logfiles located in directory /var/log/.
</p>

<p>
According to your requirements and the amount of users using your installation 
the mysql database system and php may need adjustments. Details are specified in 
chapter <a href="#K11">MySQL and PHP adjustments</a>.
</p>

<p>
<em>back to <a href="#I">Content</a></em>
</p>

<!--
********************************************************************************
Ubuntu
********************************************************************************
-->

<a id="K8"><h4>Ubuntu</h4></a>

<table border="1">
<tbody><tr>
<td>Installer command: </td>
<td> apt-get und aptitude </td>
</tr>
</tbody></table>

<p>
Available versions:
</p>

<table border="1">
<tbody>
<tr>
<td> For Ubuntu 14.04 LTS :</td>
<td> xUbuntu_14.04 </td>
</tr>
<tr>
<td> For Ubuntu 15.10 LTS :</td>
<td> xUbuntu_15.10 </td>
</tr>
<tr>
<td> For Ubuntu 16.04 LTS :</td>
<td> xUbuntu_16.04 </td>
</tr>
</tbody>
</table>

<p>
<em>Step 1:</em>
</p>

<p>
Setup the needed Stylite repository.
</p>

<p>
Switch to directory /etc/apt/sources.list.d 
</p>

<pre>cd /etc/apt/sources.list.d/
</pre>

<p>
Create file stylite-epl.sources.list
</p>

<pre>vi stylite-epl.sources.list
</pre>

<p>
with following content:
</p>

<pre># Stylite EPL repository
deb http://USER:PASSWORD@download.stylite.de/repos/stylite-epl/VERSION/ ./
</pre>

<p>
Replace USER and PASSWORD with your download login credentials and VERSION 
with your Ubuntu version, e.g: 
</p>

<pre># Stylite EPL repository
deb http://peter:secret@download.stylite.de/repos/stylite-epl/xUbuntu_16.04/ ./
</pre>

<p>
Save the file.
</p>

<p>
<em>Step 2:</em>
</p>

<p>
Import the download PGP keys with following command 
(replace USER and PASSWORD with your download login credentials):
</p>

<pre>wget -O - http://USER:PASSWORD@download.stylite.de/build%40stylite.de | apt-key add -
</pre>

<p>
<em>Step 3:</em>
</p>

<p>
Update aptitude with:
</p>

<pre>aptitude update
</pre>

<p>
Install the database server, web server and the EGroupware software with:
</p>

<pre>aptitude install mysql-server egroupware-epl apache2-mpm-prefork

Off Version 15.04 and higher use:

aptitude install egroupware-epl
</pre>

<p>
During the installation you will be prompted to enter user and passwords
for the mysql server etc.; If you have already installed mysql-server with 
a given mysql root password, you need to enter the given password if you 
are prompted to enter the mysql root password.
</p>

<p>
<em>All versions</em>
</p>

<p>
After successful installation the EGroupware login credentials are 
written at the end of the file /root/egroupware-epl-install.log. 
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
If errors occur during the installation you will find hints 
and error descriptions in /root/egroupware-epl-install.log 
and in logfiles located in directory /var/log/. 
</p>

<p>
According to your requirements and the amount of users using your installation 
the mysql database system and php may need adjustments. Details are specified in 
chapter <a href="#K11">MySQL and PHP adjustments</a>.
</p>

<p>
<em>back to <a href="#I">Content</a></em>
</p>




<a id="K9"><h3>The Post-Install Script</h3></a>

<p>
At the end of the previous described installation with repositories a script
configures the major part you normally do with the EGroupware setup panels.
</p>

<p>
The post-install script executes this function.
It is located in and named:
</p>

<pre>/usr/share/egroupware/doc/rpm-build/post_install.php
</pre>

<p>
The below listed option values of the script can be stored temporarily in a
environment variable called EGW_POST_INSTALL with export before you use yum, aptitude 
respectively zypper to install EGroupware.
</p>

<pre>Usage: ./egroupware/doc/rpm-build/post_install.php [-h|--help] [-v|--verbose] [--distro=(suse|rh|debian)] [options, ...] 

options and their defaults: 
--php /usr/bin/php 
--source_dir /usr/share/egroupware 
--data_dir /var/lib/egroupware 
--header $data_dir/header.inc.php 
--setup-cli $source_dir/setup/setup-cli.php 
--domain default 
--config_user admin 
--config_passwd &lt;16 char random string&gt; 
--db_type mysql 
--db_host localhost 
--db_port 3306 
--db_name egroupware 
--db_user egroupware 
--db_pass &lt;16 char random string&gt;
--db_grant_host localhost 
--db_root root 
--db_root_pw 
--backup 
--admin_user sysop 
--admin_passwd &lt;16 char random string&gt; 
--lang de 
--charset utf-8 
--start_db /usr/sbin/service mysql 
--autostart_db /usr/sbin/update-rc.d mysql defaults 
--start_webserver /usr/sbin/service apache2 
--autostart_webserver /usr/sbin/update-rc.d apache2 defaults 
--distro debian 
--account-auth sql 
--account_min_id 
--ldap_suffix dc=local 
--ldap_host localhost 
--ldap_admin cn=admin,$suffix 
--ldap_admin_pw 
--ldap_base o=$domain,$suffix 
--ldap_root_dn cn=admin,$base 
--ldap_root_pw &lt;16 char random string&gt;
--ldap_context ou=accounts,$base 
--ldap_search_filter (uid=%user) 
--ldap_group_context ou=groups,$base 
--mailserver 
--smtpserver localhost,25 
--postfix 
--cyrus 
--sieve 
</pre>

<p>
Examples for using EGW_POST_INSTALL are:
</p>

<pre>EGW_POST_INSTALL='--db_root_pw secret --db_root root' yum install egroupware-epl

export EGW_POST_INSTALL='--db_port 5432 --db_type=postgres --db_host=localhost'
aptitude install egroupware-epl

/usr/share/egroupware/doc/rpm-build/post_install.php --distro=rh --start_db /usr/sbin/service mysql

</pre>

<p>
<em>back to <a href="#I">Content</a></em>
</p>



<a id="K10"><h3>Embed Samba/CIFS Shares into EGroupware Filemanager</h3></a>

<p>
<em>Prerequisite</em>
</p>

<p>
If not already installed, install the packages php-ldap and php-pecl-smbcw 
(additional needed packages will be installed as dependend packages).
</p>

<p>
Please note, that the package names can be vary dpendend on your Distrbution and
PHP-Version. Use the search/list options of your installer to find the 
correct package name if you get a message like package not found. 
</p>

<pre>Debian/Ubuntu

aptitude install php5-pecl-smb
aptitude install php5-ldap

CentOS/RedHat

yum install php-pecl-smbcw
yum install php-ldap

SuSE/SLES

zypper install php5-ldap
zypper install php-pecl-smbcw

</pre>

<p>
<em>embed direcotries </em>
</p>

<p>
After the packages as described under prerequisites are installed execute
the steps in a Terminal as follows:
</p>

<p>
under Samba 3
</p>

<pre>cd /usr/share/egroupware/

enter following command in one line to mount your home share (replace &lt;…&gt; with your values):

filemanager/cli.php mount --user root_admin --password &lt;admin pw&gt; 'smb://$user:$pass@&lt;samba-server&gt;/$user' '/MyDocuments'

Analog any other share may be mounted:

filemanager/cli.php mount --user root_admin --password &lt;amdin pw&gt; 'smb://$user:$pass@&lt;samba-server&gt;/directory' '/directory'

Remarks: 
the “root_admin” is the setup admin user (the “admin” may be named different in your installation) with the 
mandatory header “root_”

in smb://...&lt;samba-server&gt;/$user stands “$user” for the directory 
that is to mount (for the most part, users home share) – the following with “blank” 
separated “directory” is the EGroupware directory the samba directory will be bind to
</pre>

<p>
under Samba 4
</p>

<pre>Under Samba 4 the Domain must be prefixed:
smb://domain\$user:$pass@host/share

e.g: 
filemanager/cli.php mount --user root_admin --password &lt;your pw&gt; 'smb://domain\$user:$pass@&lt;samba-server&gt;/$user' '/MyDocuments'
</pre>

<pre>invoking
filemanager/cli.php
without options show all possible options of the command.
</pre>

<p>
With smb://&lt;samba_server&gt;/&lt;direcotry&gt; embedded directories 
and the EGroupware target directory will be stored in the EGroupware Database
and mounted with every access by User and Password of the User 
EGroupware session. 
</p>

<p>
<em>Connectivity-Tests in Case of Problems</em>
</p>

<p>
With the above mentioned packets the program “smbclient” was also installed. 
This program lets you test the connectivity to your samba-server in case of troubles.
</p>

<pre>An example:

The example-sambaserver has IP = 192.168.48.12 the share you want to see is: files

The example userid = karl  with password = xab
(please replace with your server/userdata)

then the commandline command is like follows:
smbclient -I 192.168.48.12 -U karl \\\\192.168.48.12\\files
or:
smbclient //192.168.48.12/files -U karl

with adding the option “-d 4” you get more debug messages:
smbclient -I 192.168.48.12 -U karl \\\\192.168.48.12\\files -d 4
smbclient //192.168.48.12/files -U karl -d 4

With: 
smbclient --list=192.168.48.12 --user=karl

you get more information about your samba shares and workgroups.

After successful connect you will be prompted for the password. Is the password 
accepted, you are seeing the content of the “files” directory with “dir”.
In case of errors, use adding option “-d 4” to the command to get more detailed 
debug messages for finding out what went wrong (Network, Firewall, samba service name etc.).
</pre>

<p>
<em>back to <a href="#I">Content</a></em>
</p>

<a id="K11"><h3>MySQL and PHP adjustments</h3></a>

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

<a id="K12"><h3>Setup SSL (https) access to your EGroupware</h3></a>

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

<a id="K13"><h3>Keeping your Installation up to date</h3></a>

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

<a id="K14"><h3>Activate License</h3></a>

<p>
From Stylite EGroupware EPL version 14 on a license system is established.
</p>

<p>
With the purchase of your Stylite EGroupware EPL, you got a 
license for a certain amount of users in EGroupware.
</p>

<p>
To be able to add users within EGroupware EPL, you need to 
activate your license.
</p>

<p>
Activate your license as follows:
</p>

<ul>
	<li>login into your EGroupware with the admin user; standard 
	    installation admin user is sysop</li>
	<li>choose module Admin</li>
	<li>in the left small window below Admin, click on the plus symbol 
	    to open the applications list</li>
	<li>another click on the plus symbol of EPL-Features show you 
	    the License Key option; click on it to select the option</li>
	<li>in the right window the licensekey management is now shown</li>
	<li>into the fields of username and password write your MyStylite 
	    user and password and click save</li>
	<li>your license is now active</li>
</ul>


<hr>

<p>
<em>back to <a href="#I">Content</a></em>
</p>

<hr>
<h5>End of Document</h5>
<hr>
