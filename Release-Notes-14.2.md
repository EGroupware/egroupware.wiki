> [Wiki](Home) ▸ **Release Notes 14.2**  

<h1>Release Notes for EGroupware Version 14.2</h1>

<div><strong><span style="font-size: 10pt; font-family: Arial;">What's new in EGroupware 14.2?</span></strong></div>

<div>
<p>It contains many improvements AND lot's of bugfixes over the 14.1&nbsp;release. To name a few:</p>

<ul>
	<li>Dropbox like sharing of files</li>
	<li>Tablet support for EGroupware</li>
	<li>Home app is back in form of a customizable dashboard</li>
	<li>for a full list and for technical details see the&nbsp;<a href="http://www.egroupware.org/technical/technical-information/security-and-maintenance-releases.html" target="_blank">changelog</a>&nbsp;and diverse <a href="http://www.egroupware.org/start/blog-news" target="_blank">blog posts</a></li>
</ul>

<p>Manual install OR update instruction are available at&nbsp;http://www.egroupware.org/technical/technical-information/installation-instructions-and-requirements.html.<br />
<em>Linked document currenlty describes installation of EPL version which requires credentials to access EPL download server!</em><br />
For community version you should follow the instructions about PHP version and installing a database, then go to <a href="http://software.opensuse.org/download.html?project=server%3AeGroupWare%3Atrunk&amp;package=egroupware-epl" target="_blank">open build server</a>&nbsp;to create the repository entry and install <strong>egroupware-epl</strong> package.&nbsp;</p>

<p><strong>Recommended installation</strong>&nbsp;is via&nbsp;<strong>server:eGroupware repository</strong><em><strong>&nbsp;</strong></em>from&nbsp;<a href="http://software.opensuse.org/download/server:/eGroupWare/">open build service</a>, as its the only way allowing easy automatic updates:</p>

<ul>
	<li><a href="http://software.opensuse.org/download.html?project=server%3AeGroupWare%3Atrunk&amp;package=egroupware-epl" style="color: rgb(12, 93, 165); line-height: 22.399999618530273px; margin: 0px; padding: 0px; border: 0px; outline: 0px; text-decoration: none; white-space: nowrap; background: transparent;" target="_blank">RPM and DEB packages from open build service</a><span style="line-height: 22.399999618530273px;">: openSUSE 12/13.*, SLES 11 SP2/3 or&nbsp;12, Fedora 17-19, RHEL 5-7, CentOS 5-7, Mandriva 2009/10, Debian, Ubuntu</span></li>
	<li><a href="http://sourceforge.net/projects/egroupware/files/eGroupware-14.1/" style="color: rgb(12, 93, 165); line-height: 22.399999618530273px; margin: 0px; padding: 0px; border: 0px; outline: 0px; text-decoration: none; white-space: nowrap; background: transparent;" target="_blank">*.tar.gz, *.tar.bz2, *.zip packages from sourceforge.net</a><span style="line-height: 22.399999618530273px;">:&nbsp;</span><strong style="line-height: 22.399999618530273px; margin: 0px; padding: 0px; border: 0px; outline: 0px; background: transparent;"><em style="margin: 0px; padding: 0px; border: 0px; outline: 0px; background: transparent;">we stongly recommend to use rpm or deb packages!</em></strong></li>
</ul>

<div>
<p>Dependencies</p>

<ul>
	<li>minimum PHP 5.3.3+, recommended PHP 5.5 (with required php.ini setting "<strong>mbstring.func_overload = 0</strong>", this is major change from 1.8!)</li>
	<li>!MariaDB 5.1+ or MySQL 5.1+, recommended 5.5+</li>
	<li>Postgres 9.1+</li>
</ul>

<h3>Please note / Erata:</h3>

<ul>
	<li>Make <strong>backups of your Database</strong> before attempting the update, noone can help you without a backup!</li>
	<li>Default template set in 14.2 is Pixelegg with Stylite as alternative. Both deliver best performance because of client-side caching.<br />
	If you run into a problem with old idots template set, please try again with Pixelegg or Stylite. Next versio 15.1 will no longer include Idots.</li>
	<li>Sharing of files around or bigger then your PHP memory-limit require to generate a new header.inc.php via lower login of setup!</li>
	<li>14.2 contains now all PHP dependencies in a folder called vendor, no more need to install PEAR!</li>
	<li>To speed up PHP you should&nbsp;<strong>install an opcode cache like opcache</strong>&nbsp;(or PHP 5.4 only APC)</li>
	<li>EGroupware relies havily on caching: it does this by default in filesystem, to improve speed you should install&nbsp;<strong>APC or APCu PHP externsion</strong>&nbsp;with at least 128MB memory (apc.shm_size * apc.shm_segments &gt;= 128MB)<span style="color: rgb(0, 0, 0); font-family: sans-serif; font-size: 12px; font-weight: bold; line-height: normal; background-color: rgb(204, 204, 255);"><font color="#000000" face="sans-serif"><b>&nbsp;</b></font></span></li>
	<li><span style="line-height: 1.6;">EGroupware contains&nbsp;since 14.1 no longer a group administration, if you used 1.8 AND submitted a usage-statistic&nbsp;before October 2014, you are eligible to our ((GroupAdmin1.8CE|free group administration app))</span></li>
	<li><strong style="line-height: 1.6;">EGroupware packages</strong><span style="line-height: 1.6;">&nbsp;from 1.8 on run an&nbsp;</span><strong style="line-height: 1.6;">automatic installation or update</strong><span style="line-height: 1.6;">&nbsp;with the package installation:</span></li>
	<li>
	<ul>
		<li>EGroupware packages (.rpm or .deb) are the recommend&nbsp;<strong>installtion under Linux</strong>, as they allow automatic bugfix, security or maintenance updates
		<ul>
			<li>add server:eGroupware repository from&nbsp;<a href="http://software.opensuse.org/download/server:/eGroupWare/">open build service</a>&nbsp;to the package repositories of your system (see your system administration guide)</li>
			<li><strong>Installation</strong>: expects a local MySQL database with empty root password (default for new systems), it creates a database and user "egroupware" with a random password<br />
			(If you require something else, let automatic installation fail and run&nbsp;<strong>/usr/share/egroupware/doc/rpm-build/post_install --help&nbsp;</strong>for further options.)</li>
			<li>To select a language other then your system default use eg.:&nbsp;<strong>LANG=de zypper install egroupware</strong>&nbsp;(or yum, aptitude, urpmi, ...)</li>
			<li><strong>Updates</strong>: only requires a working package installation, regardless of database or instance names (eg. all 1.6 package installs will update automatically)</li>
			<li>all 1.8+ egroupware package installation / updates write a log to /root/egroupware-install.log (contain also initial setup and egroupware users and passwords)</li>
		</ul>
		</li>
	</ul>
	</li>
	<li>Package installation creates or requires the following filesystem layout:
	<ul>
		<li>/usr/share/egroupware EGroupware sources mapped via alias as /egroupware into every vhost (/etc/(httpd|apache2)/conf.d/egroupware.conf)</li>
		<li>/var/lib/egroupware/header.inc.php EGroupware configuration file symlinked from /usr/share/egroupware/header.inc.php</li>
		<li>/var/lib/egroupware/default/files EGroupware files of instance named default</li>
		<li>/var/lib/egroupware/default/backup EGroupware backups of instance default</li>
	</ul>
	</li>
	<li>To&nbsp;<strong>migrate</strong>&nbsp;a previous archive installation in the docroot&nbsp;<strong>to a recommeded package installation</strong>:
	<ul>
		<li>install egroupware package, which will probably fail because you have a MySQL root password set (that's ok)</li>
		<li>move your EGroupware files and backup directory to the above location AND change it in Setup &gt;&gt; Configuration</li>
		<li>move your header.inc.php to /var/lib/egroupware and symlink it from the old location</li>
		<li>your existing installation should still be working after these changes!</li>
		<li>edit your header.inc.php to use "/usr/share/egroupware" as EGW_SERVER_ROOT</li>
		<li>after restarting Apache you should be able to access the new EGroupware install under http(s)://your.domain/egroupware</li>
		<li>go a last time to setup to run the manual update</li>
	</ul>
	</li>
	<li>You need a&nbsp;<strong>valid timezone</strong>&nbsp;like eg. "Europe/Berlin" in your php.ini (Debian/Ubuntu default of "System/Localtime" is NOT sufficient !!!!)</li>
	<li>CalDAV or CardDAV autoconfiguration for&nbsp;<strong>Mac or iPhone</strong>&nbsp;iCal or contacts app require some redirects documented in&nbsp;<a href="http://svn.stylite.de/egroupware/trunk/egroupware/groupdav.htaccess" target="_blank">groupdav.htaccess</a>&nbsp;in EGroupware root</li>
	<li><strong>RHEL or !CentOS 6</strong>&nbsp;(or 5.6+ php53) PHP&nbsp;<span style="text-decoration: underline;">no longer contains</span>&nbsp;php-mcrypt, you have to use the&nbsp;<a href="http://fedoraproject.org/wiki/EPEL" target="_blank">EPEL repository</a>!</li>
	<li><strong>RHEL or !CentOS 5</strong>&nbsp;only come with&nbsp;<strong>PHP 5.1.6</strong>, which&nbsp;<span style="text-decoration: underline;">no longer work</span>&nbsp;with EGroupware 14.1!<br />
	Either use the<strong>&nbsp;<span style="text-decoration: underline;">recomended</span>&nbsp;php55u</strong>&nbsp;or php54 packages from&nbsp;<a href="http://iuscommunity.org/Docs/ClientUsageGuide" target="_blank">IUS commuity project</a>, which have to be installed&nbsp;<span style="text-decoration: underline;">before</span>&nbsp;EGroupware itself.<br />
	Or use&nbsp;<strong>php53</strong>&nbsp;packages from&nbsp;<strong>RHEL or !CentOS 5.6+</strong>, which also have to be installed&nbsp;<span style="text-decoration: underline;">before</span>&nbsp;you install EGroupware itself and additionally require EPEL, see above.</li>
	<li>The way&nbsp;<strong>mail accounts</strong>&nbsp;are created and stored have changed completly between 1.8 and&nbsp;14.1 (no concern if you update from 14.1!)
	<ul>
		<li>update tries to migrate your !EMailAdmin profiles and !FeLaMiMail personal accounts, but due to different way accounts are set up now, this might not allways succeed</li>
		<li>if automatic update fails, go to admin, right click on an account and select mail account from context menu to manually fix or delete broken mail account</li>
		<li>new mail accounts can either be for a single user or multiple users eg. a group or everyone</li>
		<li>new mail code&nbsp;<strong>requires php.ini setting&nbsp;<em>mbstring.func_overload = 0</em></strong></li>
		<li>PHP imap externsion is NO longer required</li>
	</ul>
	</li>
</ul>
</div>
</div>
> [Wiki](Home) ▸ **Release Notes 14.2**