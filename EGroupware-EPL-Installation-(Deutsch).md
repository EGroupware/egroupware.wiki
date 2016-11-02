
<a id="I"><h3>Inhalt</h3></a>
<ul>
  <li><a href="#K1">Kurzübersicht</a></li>
  <li><a href="#K2">Der Stylite AG Downloadserver</a></li>
  <li><a href="#K3">Was muss ich bei einer bereits vorhandenen EGroupware 
                    Installation sichern</a></li>
  <li><a href="#K4">Die EGroupware EPL Installation über die Pakete aus 
                    dem Stylite Repository</a></li>
  <ul>
    <li><a href="#K5">RedHat und CentOS</a></li>
    <li><a href="#K6">SuSE (SLES und OpenSuSE)</a></li>
    <li><a href="#K7">Debian</a></li>
    <li><a href="#K8">Ubuntu</a></li>
  </ul>
  <li><a href="#K9">Das Post-Install Script</a></li>
  <li><a href="#K10">Einbinden von Samba/CIFS Verzeichnissen in den EGroupware Dateimanager</a></li>
  <li><a href="#K11">MySQL und PHP Anpassungen</a></li>
  <li><a href="#K12">SSL (https) Zugang zu Ihrer EGroupware einrichten</a></li>
  <li><a href="#K13">Aktualisierung Ihrer Installation</a></li>
  <li><a href="#K14">Lizenz aktivieren</a></li>
</ul>


<hr>

<a id="K1"><h3>Kurzübersicht</h3></a>

<p>
Die Anwendung EGroupware wird von einem zentralen Webserver nach außen 
präsentiert. 
Als „Client” des Anwenders dient ein Standard Webbrowser.  
Damit ist die Anwendung EGroupware universell verfügbar.
</p>

<p>
Als Datenspeicher wird eine SQL-Datenbank und das Dateisystem des Webservers 
genutzt.
</p>

<p>
Die EGroupware selbst besteht aus php-, javascript-, html- und css-Programmcode, 
das in einem Verzeichnis im Dateisystem installiert wird. Bei einer 
Standardinstallation 
ist es das Verzeichnis <em>/usr/share/egroupware/</em>.
</p>

<p>
Eine Installation der EGroupware besteht aus folgenden Arbeitsschritten:
</p>

<ul>
	<li>Bereitstellen eines Servers mit Betriebssystem - vorzugsweise Linux</li>
	<li>Installation einer Webserversoftware wie z.B. apache (httpd)</li>
	<li>Installation der Scriptsprache „php” mit den Erweiterungen 
	„pear” und „pecl”</li>
	<li>Installation einer SQL Datenbanksoftware</li>
	<li>Installation der EGroupware Software</li>
	<li>Konfiguration des Webservers, der Scriptsprache „php” und 
	des Datenbankservers</li>
	<li>erstellen der EGroupware Datenbank und deren Tabellen und das
	    Ausführen der weiteren EGroupware „Setup” Schritte</li>
	<li>ab Stylite EGroupware EPL Version 14 aktivieren Ihrer Lizenz</li>
</ul>

<p>
Mit dem Bereitstellen der EGroupware EPL Paket Distribution für Linux 
auf dem Stylite AG Downloadserver vereinfacht sich dieser Prozess auf 
folgende Schritte:
</p>

<ul>
	<li>Bereitstellen eines Linux Servers - hier genügt jetzt das von 
	vielen Distributionen bereitgestellte minimal Installationsmedium</li>
	<li>Hinzufügen des Stylite AG Downloadserver Paketpfades der jeweiligen 
	Linux Distribution in den Repository-Daten des jeweiligen Linux 
	Distributionsinstallers</li>
	<li>ein Update/Install mit dem jeweiligen Distributionsinstaller; 
	    es werden mit der EGroupware Software auch alle benötigten Zusatzpakete installiert</li>
	<li>eventuell Anwenderwünschen folgend von der Standardinstallation 
	abweichende Konfigurationsanpassungen</li>
</ul>

<p>
Der Stylite AG Support steht Ihnen für Fragen zur Installation jederzeit zur
Verfügung. Bitte wenden Sie sich an uns sollten Ihre Installationswünsche
von dem hier beschriebenen Standard abweichen.
</p>

<a id="K2"><h3>Der Stylite AG Downloadserver</h3></a>

<p>
Mit dem Erwerb der EGroupware EPL wurden Ihnen die Zugangsdaten zum Stylite 
Downloadserver unter „EPL Software Repository” mitgeteilt. Auf dem 
Downloadserver finden Sie die verfügbaren Repository Pakete unter:
<a href="http://download.stylite.de/repos/stylite-epl/" target="_blank">
http://download.stylite.de/repos/stylite-epl/</a>.
</p>

<p>
Bitte prüfen Sie gegebenenfalls an dieser Stelle ob für Ihre Linux 
Version ein Paket verfügbar ist. Wir bemühen uns innerhalb 1-2 Wochen 
nach Neuerscheinen eines Linux Distributionsrelease ein entsprechendes Paket 
verfügbar zu machen.
</p>



<a id="K3"><h3>Was muss ich bei einer bereits vorhandenen EGroupware 
Installation sichern</h3></a>

<p>
Bevor Sie bei einer vorhanden EGroupware Installation mit der Installation 
beginnen, sollten Sie folgendes sichern:
</p>

<ul>
	<li>den EGroupware Datenbank Inhalt</li>
	<li>das „Files” und „Backup” Verzeichnis auf 
	dem Dateisystem</li>
</ul>

<p>
Die Datenbanksicherung können Sie am einfachsten in der EGroupware 
als Benutzer mit Administrator-Rechten unter dem Modul 
„Admin” - „DB Datensicherung und Wiederherstellung” 
machen; den gleichen Punkt finden Sie aber auch im EGroupware Setup. 
Die Datenbanksicherung wird im Dateisystem unter „Backup” 
(/&lt;Pfad des Datensicherungsverzeichnis&gt;/backup/) abgelegt. Die zu 
sichernden Verzeichnispfade finden Sie in Ihrem EGroupware 
Setup unter „Gegenwärtige Konfiguration überarbeiten”:
</p>

<ul>
	<li>„Vollständiger Pfad für Benutzer und Gruppendateien”</li>
	<li>„Vollständiger Pfad für das Datensicherungsverzeichnis”</li>
</ul>

<p>
Der Standard Pfad der zu sichernden Verzeichnisse im Dateisystem ist: 
/var/lib/egroupware/ 
</p>

<p>
Nach der Installation müssen Sie in das EGroupware setup, um die 
vorhandenen Datenbanktabellen auf die neue Version zu migrieren. Ihr bisheriges 
Egroupware Datenbank Passwort können Sie dazu in der 
/var/lib/egroupware/header.inc.php eintragen. 
Die Variablen heissen:  db_user und db_pass.
</p>

<a id="K4"><h3>Die EGroupware EPL Installation über die Pakete aus dem 
Stylite Repository</h3></a>

<p>
Bei allen Distributionen sind die Installationsschritte als Benutzer 
<em> root </em> mit den dazugehörenden Rechten auszuführen.
</p>

<p>
Bitte beachten Sie, dass Ihr Netzwerk für http/80, https/443 bzw. Ihre Firewall
entspechend für diesen Server eingerichtet wird.
</p>

<p>
Hilfe zu den benutzten Befehlen erhalten Sie auch auf Ihrem System über die
sogenannten Manual-Pages mit dem Aufruf <em>man Befehlsname</em> oder auch in dem Sie
den Befehl mit der Option <em>-h</em> bzw. <em>--help</em> aufrufen. Meistens wird 
Ihnen auch eine sogenannte Gebrauchsangabe (usage) gegeben, wenn Sie den Befehl
ohne Optionen und anderen Angaben eingeben.
</p>

<p>
<em>Zurück zum  <a href="#I">Inhaltsverzeichnis</a></em>
</p>

<!--
********************************************************************************
RedHat und CentOS
********************************************************************************
-->

<a id="K5"><h4>RedHat und CentOS</h4></a>

<table border="1">
<tbody><tr>
<td>Commandline Installer: </td>
<td> yum (rpm)</td>
</tr>
</tbody></table>

<p>
Verfügbare Versionen:
</p>

<table border="1">
<tbody>

<tr>
<td> für alle RedHat und CentOS 6.x :</td>
<td>RHEL_6 </td>
</tr>
<tr>
<td> für alle RedHat und CentOS 7.x :</td>
<td>RHEL_7 </td>
</tr>
</tbody>
</table>

<p>
Besonderheit RedHat und CentOS: SE-Linux
</p>

<p>
SE-Linux enforced kann zu Problemen führen bei den Berechtigungen auf 
Verzeichnispfade, die für den Webserver und die MySQL Datenbank im Zugriff 
sein müssen. Es schadet aber nicht für die Installation das SE-Linux 
auszuschalten und die Zugriffsberechtigungen später zu setzen. 
Für die EGroupware Standardverzeichnisse werden Sie bei der Installation 
gesetzt. SE-Linux wird ausgeschaltet, indem in der /etc/selinux/config die 
Variable SELINUX=enforcing auf SELINUX=disabled gesetzt wird.
Diese Änderung wird nur nach einem Neustart/Reboot des Systems wirksam! 
</p>

<p>
Bitte informieren Sie sich auf:
<a href="http://wiki.centos.org/HowTos/SELinux" target="_blank">
http://wiki.centos.org/HowTos/SELinux</a>
über die Funktionsweise und das Wie von SE-Linux.
</p>

<p>
<em>Bitte beachten:</em> für CentOS 7 und RedHat 7 unterscheidet sich die 
Installation ab dem 2. Schritt von der Installation der Vorgänger-Versionen.
Mit RedHat7 / CentOS7 wurde der Wechsel von SysVinit zu Systemd gemacht. Das bedeutet
eine Umstellung des Startup Systems - bitte informieren Sie sich entspechend auf
den Redhat Dokumentationsseiten zu systemd.
<a href="https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/System_Administrators_Guide/chap-Managing_Services_with_systemd.html" target="_blank">
https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/System_Administrators_Guide/chap-Managing_Services_with_systemd.html</a>
</p>

<p>
<em>Schritt 1 - alle Versionen:</em>
</p>

<p>
Einrichten des Stylite EGroupware Repository.
</p>

<p>
Wechseln Sie in das Verzeichnis /etc/yum.repos.d/
</p>

<pre>cd /etc/yum.repos.d/
</pre>

<p>
und legen Sie die Datei stylite-epl.repo
</p>

<pre>vi stylite-epl.repo
</pre>

<p>
 mit folgendem Inhalt an: 
</p>

<pre>[stylite-epl]
name=Stylite EGroupware EPL (RHEL_VERSION)
type=rpm-md
baseurl=http://USER:PASWORT@download.stylite.de/repos/stylite-epl/VERSION/
gpgkey=http://USER:PASSWORT@download.stylite.de/repos/stylite-epl/VERSION/repodata/repomd.xml.key
gpgcheck=1
enabled=1
</pre>

<p>
Ersetzen Sie USER und PASSWORT mit Ihren Download Zugangsdaten und VERSION mit 
Ihrer RedHat, CentOS Version, z.B:
</p>

<pre>[stylite-epl]
name=Stylite EGroupware EPL (RHEL_7)
type=rpm-md
baseurl=http://peter:geheim@download.stylite.de/repos/stylite-epl/RHEL_7/
gpgkey=http://peter:geheim@download.stylite.de/repos/stylite-epl/RHEL_7/repodata/repomd.xml.key
gpgcheck=1
enabled=1
</pre>

<p>
Die Datei speichern.
</p>

<p>
<em>Schritt 2- Installation RedHat6 - CentOS6:</em>
</p>

<p>
Installation der IUS Repositories:
</p>

<p>
Wechseln Sie in das root home Verzeichnis:
</p>

<pre>cd /root
</pre>

<p>
Holen Sie sich mit wget die Installations-rpm Dateien:
(Achtung: haben Sie CentOS als Minimal Installation installiert müssen
Sie das Paket wget nachinstallieren)
</p>

<pre>yum install wget
</pre>

<p>
Für 32 Bit Rechner und die RHEL6 / CentOS6 Version:
</p>

<pre>wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/i386/ius-release-1.0-14.ius.el6.noarch.rpm
wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/i386/epel-release-6-5.noarch.rpm
wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/i386/yum-plugin-replace-0.2.7-1.ius.el6.noarch.rpm
</pre>

<p>
Für 64 Bit Rechner und die RHEL6 / CentOS6 Version:
</p>

<pre>wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/x86_64/ius-release-1.0-14.ius.el6.noarch.rpm
wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/x86_64/epel-release-6-5.noarch.rpm
wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/x86_64/yum-plugin-replace-0.2.7-1.ius.el6.noarch.rpm
</pre>

<p>
Sollten Fehler beim Download auftreten, z.B: not found, prüfen Sie bitte 
auf den Webseiten, ob eine neuere Version bereitgestellt wurde.
</p>

<p>
<a href="http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/i386/" target="_blank">
http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/i386/</a><br>
<a href="http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/x86_64/" target="_blank">
http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/x86_64/</a><br>
</p>

<p>
Nach erfolgreichem wget download sind die rpm's jetzt im /root/ Verzeichnis. Die 
IUS Repositories werden jetzt wie folgt in das /etc/yum.repos.d/ installiert:
</p>

<pre>rpm -i epel-release*.rpm
rpm -i ius-release*.rpm
rpm -i yum-plugin*
</pre>

<p>
<em>Schritt 2 - Installation RedHat7 - CentOS7:</em>
</p>

<p>
Installation des epel-release Repositories vom Fedora-Projekt:
</p>

<p>
Wechseln Sie in das root home Verzeichnis:
</p>

<pre>cd /root
</pre>

<p>
Holen Sie sich mit wget die Installations-rpm Datei:
(Achtung: haben Sie CentOS als Minimal Installation installiert müssen
Sie das Paket wget nachinstallieren)
</p>

<pre>yum install wget
</pre>

<pre>wget http://dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-8.noarch.rpm
</pre>


<p>
Sollten Fehler beim Download auftreten, z.B: not found, prüfen Sie bitte 
auf der Webseite, ob eine neuere Version bereitgestellt wurde.
</p>

<p>
<a href="http://dl.fedoraproject.org/pub/epel/7/x86_64/e/" target="_blank">
http://dl.fedoraproject.org/pub/epel/7/x86_64/e/</a><br>
</p>

<p>
Nach erfolgreichem wget download is das rpm jetzt im /root/ Verzeichnis. Das 
epel Repository wird jetzt wie folgt in das /etc/yum.repos.d/ installiert:
</p>

<pre>rpm -ivh epel-release-7-8.noarch.rpm
</pre>


<p>
<em>Schritt 3 - Installation RedHat6 - CentOS6:</em>
</p>

<p>
Nun erfolgt die eigentliche Installation der benötigten 
Software-Komponenten und der EGroupware. Setzten Sie die $LANG Variable für 
Ihre Sprache auf den entsprechenden Wert.
</p>

<pre>export LANG=de
</pre>

<p>
Püfen Sie, ob auf Ihrem Server bereits eine php Version installiert ist 
mit:
</p>

<pre>php -v
</pre>

<p>
Als Ergebnis bekommen Sie entweder die installierte php Version angezeigt oder
die Meldung: not found.
</p>

<p>
Sollten Sie auf Ihrem Server bereits eine php Version installiert haben, 
ersetzen Sie diese mit der php54 IUS Version:
</p>

<pre>yum replace php --replace-with php70u
</pre>

<p>
Haben Sie noch kein php installiert, installieren Sie es mit:
</p>

<pre>yum install php70u
</pre>

<p>
Nach erfolgter Installation von php, setzen Sie für php die Zeitzone. 
Zunächst suchen Sie die Datei php.ini im Verzeichnis /etc.
</p>

<pre>find /etc -name php.ini
</pre>

<p>
Editieren Sie die php.ini Datei und fügen Sie die Variable 
<em>date.timezone</em>
in dem entsprechenden Abschnitt der timezone Definitionen hinzu. Für 
Central Europe z.B:
</p>

<pre>date.timezone = Europe/Berlin
</pre>

<p>
Weitere Timezone Defnitionen finden Sie unter:
<a href="http://php.net/date.timezone" target="_blank">
http://php.net/date.timezone</a> und 
<a href="http://de2.php.net/manual/de/timezones.php" target="_blank">
http://de2.php.net/manual/de/timezones.php</a><br>
</p>

<p>
Installieren Sie jetz MySQL Server, die benötigten php Zusatzpakete und
EGroupware mit den folgenden Befehlen in der angegebenen Reihenfolge: 
</p>

<pre>yum install mysql-server
yum install php70u-pecl-apc
yum install php70u-ldap
yum install egroupware-epl
</pre>

<p>
<em>Schritt 3 - Installation RedHat7 - CentOS7:</em>
</p>
<p>
Nun erfolgt die eigentliche Installation der benötigten 
Software-Komponenten und der EGroupware. Setzten Sie die $LANG Variable für 
Ihre Sprache auf den entsprechenden Wert.
</p>

<pre>export LANG=de
</pre>

<p>
Püfen Sie, ob auf Ihrem Server bereits eine php Version installiert ist 
mit:
</p>

<pre>php -v
</pre>

<p>
Als Ergebnis bekommen Sie entweder die installierte php Version angezeigt oder
die Meldung: not found.
</p>

<p>
Ist bereits php installiert wird die Zeitzone wie folgt gesetzt.
</p>

<pre>find /etc -name php.ini
</pre>

<p>
Editieren Sie die php.ini Datei und fügen Sie die Variable 
<em>date.timezone</em>
in dem entsprechenden Abschnitt der timezone Definitionen hinzu. Für 
Central Europe z.B:
</p>

<pre>date.timezone = Europe/Berlin
</pre>

<p>
Weitere Timezone Defnitionen finden Sie unter:
<a href="http://php.net/date.timezone" target="_blank">
http://php.net/date.timezone</a> und 
<a href="http://de2.php.net/manual/de/timezones.php" target="_blank">
http://de2.php.net/manual/de/timezones.php</a><br>
</p>

<p>
Sollten Sie keine php Version installiert haben, setzten Sie die <em>date.timezone</em>
für php nach dem erfolgreichen Ausführen der Datenbank und EGroupware EPL Installation. 
</p>

<p>
Damit die Zeitzone erkannt wird ist ein Webserver Restart erforderlich:
</p>

<pre>systemctl restart httpd
</pre>

<p>
Installieren Sie jetz MySQL Server und EGroupware in der angegebenen Reihenfolge
(PHP, Pear, Pecl und der Webserver werden mit der EGroupware automatisch per
definierten Abhängigkeiten mit installiert):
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
Damit Ihre EGroupware über den Browser erreichbar ist setzten Sie die Ports
80/443 in der Firewall entsprechend Ihres Netzwerk-Setups.
</p>

<p>
Als Beispiel:
</p>

<pre>firewall-cmd --zone=dmz --add-port=80/tcp --permanent
firewall-cmd --zone=public --add-port=80/tcp --permanent
firewall-cmd --zone=dmz --add-port=443/tcp --permanent
firewall-cmd --zone=public --add-port=443/tcp --permanent
firewall-cmd --reload
</pre>

<p>
Damit die Services auch beim Booten des Systems gestartet werden, müssen
sie noch wie folgt enabled werden:
</p>

<pre>systemctl enable mariadb
systemctl enable httpd
</pre>

<p>
<em>Alle Versionen</em>
</p>

<p>
In der Datei /root/egroupware-epl-install.log stehen jetzt am Ende nach
erfolgreicher Installation die Logindaten Ihrer EGroupware. 
</p>

<p>
Sollten Fehler während der Installation aufgetreten sein, finden Sie
Hinweise in /root/egroupware-epl-install.log und in /var/log/yum.log.
Bitte wenden Sie sich dann gegebenenfalls an unseren Stylite AG Support, um die
Fehlerursache gemeinsam zu beheben.
</p>

<p>
Je nach geplanter Benutzeranzahl Ihrer Installation ist es sinnvoll Anpassungen
an Ihrer MySQL Datenbank vorzunehmen. Details dazu finden Sie im  
Kapitel <a href="#K11">MySQL und PHP Anpassungen</a>.
</p>

<p>
<em>Zurück zum  <a href="#I">Inhaltsverzeichnis</a></em>
</p>

<!--
********************************************************************************
SUSE SLES und openSUSE
********************************************************************************
-->

<a id="K6"><h4>SuSE (SLES und OpenSuSE)</h4></a>

<table border="1">
<tbody><tr>
<td>Commandline Installer: </td>
<td> zypper </td>
</tr>
</tbody></table>

<p>
Verfügbare Versionen:
</p>

<table border="1">
<tbody>
<tr>
<td> für OpenSuSE 13.1 :</td>
<td>openSUSE_13.1 </td>
</tr>
<tr>
<td> für OpenSuSE 13.2 :</td>
<td>openSUSE_13.2 </td>
</tr>
<tr>
<td> für SLES 12 :</td>
<td>SLE_12 </td>
</tr>
</tbody>
</table>

<p>
</p><h4>Installation OpenSUSE</h4>
<p></p>

<p>
<em>Schritt 1:</em>
</p>

<p>
Einrichten des benötigten Stylite Repository.
</p>

<p>
Wechseln Sie in das Verzeichnis /etc/zypp/repos.d/
</p>

<pre>cd /etc/zypp/repos.d/
</pre>

<p>
und legen Sie die Datei stylite-epl.repo
</p>

<pre>vi stylite-epl.repo
</pre>

<p>
mit folgendem Inhalt an: 
</p>

<pre>[stylite-epl]
name=Stylite EGroupware EPL (openSUSE VERSION)
type=rpm-md
baseurl=http://USER:PASWORT@download.stylite.de/repos/stylite-epl/VERSION/
gpgkey=http://USER:PASSWORT@download.stylite.de/repos/stylite-epl/VERSION/repodata/repomd.xml.key
gpgcheck=1
enabled=1
autorefresh=1
</pre>

<p>
Ersetzen Sie USER und PASSWORT mit Ihren Download Zugangsdaten und VERSION mit 
Ihrer openSUSE Version, z.B:
</p>

<pre>[stylite-epl]
name=Stylite EGroupware EPL (openSUSE 13.2)
type=rpm-md
baseurl=http://peter:geheim@download.stylite.de/repos/stylite-epl/openSUSE_13.2/
gpgkey=http://peter:geheim@download.stylite.de/repos/stylite-epl/openSUSE_13.2/repodata/repomd.xml.key
gpgcheck=1
enabled=1
autorefresh=1
</pre>

<p>
Die Datei speichern.
</p>

<p>
<em>Schritt 2:</em>
</p>

<p>
Installation MySQL und EGroupware
</p>

<p>
Setzten Sie die $LANG Variable für 
Ihre Sprache auf den entsprechenden Wert.
</p>

<pre>export LANG=de
</pre>

<p>
Püfen Sie, ob auf Ihrem Server bereits eine php Version installiert ist 
mit:
</p>

<pre>php -v
</pre>

<p>
Als Ergebnis bekommen Sie entweder die installierte php Version angezeigt oder
die Meldung: not found.
</p>

<p>
Sollte eine php Version installiert sein, setzen Sie für php die Zeitzone. 
Zunächst suchen Sie die Datei php.ini im Verzeichnis /etc.
</p>

<pre>find /etc -name php.ini
</pre>

<p>
Editieren Sie die php.ini Datei und fügen Sie die Variable 
<em>date.timezone</em>
in dem entsprechenden Abschnitt der timezone Definitionen hinzu. Für 
Central Europe z.B:
</p>

<pre>date.timezone = Europe/Berlin
</pre>

<p>
Weitere Timezone Defnitionen finden Sie unter:
<a href="http://php.net/date.timezone" target="_blank">
http://php.net/date.timezone</a> und 
<a href="http://de2.php.net/manual/de/timezones.php" target="_blank">
http://de2.php.net/manual/de/timezones.php</a><br>
</p>

<p>
Sollten Sie keine php Version installiert haben, setzten Sie die <em>date.timezone</em>
für php nach dem erfolgreichen Ausführen der Datenbank und EGroupware EPL Installation. 
</p>

<p>
Folgenden Befehl zur Installation des Datenbankservers und der EGroupware EPL
ausführen:
</p>

<pre>zypper install mariadb egroupware-epl
</pre>

<p>
<em>Alle Versionen</em>
</p>

<p>
In der Datei /root/egroupware-epl-install.log stehen jetzt am Ende nach
erfolgreicher Installation die Logindaten Ihrer EGroupware. 
</p>

<p>
Sollten Fehler während der Installation aufgetreten sein, finden Sie
Hinweise in /root/egroupware-epl-install.log und unter in /var/log/ befindlichen
Logdateien.
Bitte wenden Sie sich dann gegebenenfalls an unseren Stylite AG Support, um die
Fehlerursache gemeinsam zu beheben.
</p>

<p>
Je nach geplanter Benutzeranzahl Ihrer Installation ist es sinnvoll Anpassungen
an Ihrer MySQL Datenbank vorzunehmen. Details dazu finden Sie im  
Kapitel <a href="#K11">MySQL und PHP Anpassungen</a>.
</p>

<p>
</p><h4>Installation SLES</h4>
<p></p>

<p>
<em>Schritt 1:</em>
</p>

<p>
Einrichten des benötigten Stylite Repository.
</p>

<p>
Wechseln Sie in das Verzeichnis /etc/zypp/repos.d/
</p>

<pre>cd /etc/zypp/repos.d/
</pre>

<p>
und legen Sie die Datei stylite-epl.repo
</p>

<pre>vi stylite-epl.repo
</pre>

<p>
mit folgendem Inhalt an: 
</p>

<pre>[stylite-epl]
name=Stylite EGroupware EPL (SLE VERSION)
type=rpm-md
baseurl=http://USER:PASWORT@download.stylite.de/repos/stylite-epl/VERSION/
gpgkey=http://USER:PASSWORT@download.stylite.de/repos/stylite-epl/VERSION/repodata/repomd.xml.key
gpgcheck=1
enabled=1
autorefresh=1
</pre>

<p>
Ersetzen Sie USER und PASSWORT mit Ihren Download Zugangsdaten und VERSION mit 
Ihrer SLES Version, z.B:
</p>

<pre>[stylite-epl]
name=Stylite EGroupware EPL (SLE 12)
type=rpm-md
baseurl=http://peter:geheim@download.stylite.de/repos/stylite-epl/SLE_12/
gpgkey=http://peter:geheim@download.stylite.de/repos/stylite-epl/SLE_12/repodata/repomd.xml.key
gpgcheck=1
enabled=1
autorefresh=1
</pre>

<p>
Die Datei speichern.
</p>

<p>
<em>Schritt 2:</em>
</p>

<p>
Installation MySQL und EGroupware
</p>

<p>
Setzten Sie die $LANG Variable für 
Ihre Sprache auf den entsprechenden Wert.
</p>

<pre>export LANG=de
</pre>

<p>
Püfen Sie, ob auf Ihrem Server bereits eine php Version installiert ist 
mit:
</p>

<pre>php -v
</pre>

<p>
Als Ergebnis bekommen Sie entweder die installierte php Version angezeigt oder
die Meldung: not found.
</p>

<p>
Sollte eine php Version installiert sein, setzen Sie für php die Zeitzone. 
Zunächst suchen Sie die Datei php.ini im Verzeichnis /etc.
</p>

<pre>find /etc -name php.ini
</pre>

<p>
Editieren Sie die php.ini Datei und fügen Sie die Variable 
<em>date.timezone</em>
in dem entsprechenden Abschnitt der timezone Definitionen hinzu. Für 
Central Europe z.B:
</p>

<pre>date.timezone = Europe/Berlin
</pre>

<p>
Weitere Timezone Defnitionen finden Sie unter:
<a href="http://php.net/date.timezone" target="_blank">
http://php.net/date.timezone</a> und 
<a href="http://de2.php.net/manual/de/timezones.php" target="_blank">
http://de2.php.net/manual/de/timezones.php</a><br>
</p>

<p>
Sollten Sie keine php Version installiert haben, setzten Sie die <em>date.timezone</em>
für php nach dem erfolgreichen Ausführen der Datenbank und EGroupware EPL
Installation. 
</p>

<p>
Folgenden Befehl zur Installation des Datenbankservers und der EGroupware EPL
ausführen:
</p>

<pre>zypper install php54 mysql egroupware-epl
</pre>


<p>
<em>Alle Versionen</em>
</p>

<p>
In der Datei /root/egroupware-epl-install.log stehen jetzt am Ende nach
erfolgreicher Installation die Logindaten Ihrer EGroupware. 
</p>

<p>
Sollten Fehler während der Installation aufgetreten sein, finden Sie
Hinweise in /root/egroupware-epl-install.log und unter in /var/log/ befindlichen
Logdateien.
Bitte wenden Sie sich dann gegebenenfalls an unseren Stylite AG Support, um die
Fehlerursache gemeinsam zu beheben.
</p>

<p>
Je nach geplanter Benutzeranzahl Ihrer Installation ist es sinnvoll Anpassungen
an Ihrer MySQL Datenbank vorzunehmen. Details dazu finden Sie im  
Kapitel <a href="#K11">MySQL und PHP Anpassungen</a>.
</p>


<p>
<em>Zurück zum  <a href="#I">Inhaltsverzeichnis</a></em>
</p>

<!--
********************************************************************************
Debian
********************************************************************************
-->

<a id="K7"><h4>Debian</h4></a>

<table border="1">
<tbody><tr>
<td>Commandline Installer: </td>
<td> apt-get und aptitude </td>
</tr>
</tbody></table>

<p>
Verfügbare Versionen:
</p>

<table border="1">
<tbody>
<tr>
</tr><tr>
<td> für Debian 7 (Wheezy) :</td>
<td> Debian_7.0 </td>
</tr>
<tr>
<td> für Debian 8 (Jessie) :</td>
<td> Debian_8.0 </td>
</tr>
</tbody>
</table>

<p>
<em>Schritt 1:</em>
</p>

<p>
Einrichten des benötigten Stylite Repository.
</p>

<p>
Wechseln Sie in das Verzeichnis /etc/apt/sources.list.d
</p>

<pre>cd /etc/apt/sources.list.d/
</pre>

<p>
und legen Sie die Datei stylite-epl.sources.list
</p>

<pre>vi stylite-epl.sources.list
</pre>

<p>
mit folgendem Inhalt an:
</p>

<pre># Stylite EPL repository
deb http://USER:PASSWORT@download.stylite.de/repos/stylite-epl/VERSION/ ./
</pre>

<p>
Ersetzten Sie USER und PASSWORT mit Ihren Download Zugangsdaten und VERSION
mit Ihrer Debian Version, z.B:
</p>

<pre># Stylite EPL repository
deb http://peter:geheim@download.stylite.de/repos/stylite-epl/Debian_8.0/ ./
</pre>

<p>
Die Datei speichern.
</p>

<p>
<em>Schritt 2:</em>
</p>

<p>
Importieren der Download PGP Keys mit folgendem Befehl 
(bitte USER und PASSWORT mit Ihren Download Zugangsdaten ersetzen):
</p>

<pre>wget -O - http://USER:PASSWORT@download.stylite.de/build%40stylite.de | apt-key add -
</pre>

<p>
<em>Schritt 3:</em>
</p>

<p>
Die Repository Informationen auffrischen mit:
</p>

<pre>aptitude update
</pre>

<p>
Installation des Datenbankservers, Webservers und der EGroupware mit:
</p>

<pre>aptitude install mysql-server egroupware-epl apache2-mpm-prefork
</pre>

<p>
Während der Installation werden Sie interaktiv dazu aufgefordert die
notwendigen Benutzer und Passwörter für den MySQL Server usw. einzugeben; 
Ist bereits der MySQL Server installiert gewesen, muss das bereits vorhandene
MySQL <em>root</em> Passwort bei diesem Schritt eingegeben werden. 
</p>

<p>
<em>Alle Versionen</em>
</p>

<p>
In der Datei /root/egroupware-epl-install.log stehen jetzt am Ende nach
erfolgreicher Installation die Logindaten Ihrer EGroupware. 
</p>

<p>
Setzen Sie für php die Zeitzone. 
Zunächst suchen Sie die Datei php.ini im Verzeichnis /etc.
</p>

<pre>find /etc -name php.ini
</pre>

<p>
Editieren Sie die php.ini Datei und fügen Sie die Variable 
<em>date.timezone</em>
in dem entsprechenden Abschnitt der timezone Definitionen hinzu. Für 
Central Europe z.B:
</p>

<pre>date.timezone = Europe/Berlin
</pre>

<p>
Weitere Timezone Defnitionen finden Sie unter:
<a href="http://php.net/date.timezone" target="_blank">
http://php.net/date.timezone</a> und 
<a href="http://de2.php.net/manual/de/timezones.php" target="_blank">
http://de2.php.net/manual/de/timezones.php</a><br>
</p>

<p>
Sollten Fehler während der Installation aufgetreten sein, finden Sie
Hinweise in /root/egroupware-epl-install.log und unter in /var/log/ befindlichen
Logdateien.
Bitte wenden Sie sich dann gegebenenfalls an unseren Stylite AG Support, um die
Fehlerursache gemeinsam zu beheben.
</p>

<p>
Je nach geplanter Benutzeranzahl Ihrer Installation ist es sinnvoll Anpassungen
an Ihrer MySQL Datenbank vorzunehmen. Details dazu finden Sie im  
Kapitel <a href="#K11">MySQL und PHP Anpassungen</a>.
</p>

<p>
<em>Zurück zum  <a href="#I">Inhaltsverzeichnis</a></em>
</p>

<!--
********************************************************************************
Ubuntu
********************************************************************************
-->

<a id="K8"><h4>Ubuntu</h4></a>

<table border="1">
<tbody><tr>
<td>Commandline Installer: </td>
<td> apt-get und aptitude </td>
</tr>
</tbody></table>

<p>
Verfügbare Versionen:
</p>

<table border="1">
<tbody>
<tr>
<td> für Ubuntu 14.04 LTS :</td>
<td> xUbuntu_14.04 </td>
</tr>
<tr>
<td> für Ubuntu 15.10 :</td>
<td> xUbuntu_15.10 </td>
</tr>
<tr>
<td> für Ubuntu 16.04 LTS :</td>
<td> xUbuntu_16.04 </td>
</tr>
</tbody>
</table>

<p>
<em>Schritt 1:</em>
</p>

<p>
Einrichten des benötigten Stylite Repository.
</p>

<p>
Wechseln Sie in das Verzeichnis /etc/apt/sources.list.d
</p>

<pre>cd /etc/apt/sources.list.d/
</pre>

<p>
und legen Sie die Datei stylite-epl.sources.list
</p>

<pre>vi stylite-epl.sources.list
</pre>

<p>
mit folgendem Inhalt an:
</p>

<pre># Stylite EPL repository
deb http://USER:PASSWORT@download.stylite.de/repos/stylite-epl/VERSION/ ./
</pre>

<p>
Ersetzten Sie USER und PASSWORT mit Ihren Download Zugangsdaten und VERSION
mit Ihrer Ubuntu Version, z.B:
</p>

<pre># Stylite EPL repository
deb http://peter:geheim@download.stylite.de/repos/stylite-epl/xUbuntu_16.04/ ./
</pre>

<p>
Die Datei speichern.
</p>

<p>
<em>Schritt 2:</em>
</p>

<p>
Importieren der Download PGP Keys mit folgendem Befehl 
(bitte USER und PASSWORT mit Ihren Download Zugangsdaten ersetzen):
</p>

<pre>wget -O - http://USER:PASSWORT@download.stylite.de/build%40stylite.de | apt-key add -
</pre>

<p>
<em>Schritt 3:</em>
</p>

<p>
Die Repository Informationen auffrischen mit:
</p>

<pre>aptitude update
</pre>

<p>
Installation des Datenbankservers, Webservers und der EGroupware mit:
</p>

<pre>aptitude install mysql-server egroupware-epl apache2-mpm-prefork

Ab Ubuntu 15.04 bitte:

aptitude install egroupware-epl
</pre>

<p>
Während der Installation werden Sie interaktiv dazu aufgefordert die
notwendigen Benutzer und Passwörter für den MySQL Server usw. einzugeben; 
Ist bereits der MySQL Server installiert gewesen, muss das bereits vorhandene
MySQL <em>root</em> Passwort bei diesem Schritt eingegeben werden. 
</p>

<p>
<em>Alle Versionen</em>
</p>

<p>
In der Datei /root/egroupware-epl-install.log stehen jetzt am Ende nach
erfolgreicher Installation die Logindaten Ihrer EGroupware. 
</p>

<p>
Setzen Sie für php die Zeitzone. 
Zunächst suchen Sie die Datei php.ini im Verzeichnis /etc.
</p>

<pre>find /etc -name php.ini
</pre>

<p>
Editieren Sie die php.ini Datei und fügen Sie die Variable 
<em>date.timezone</em>
in dem entsprechenden Abschnitt der timezone Definitionen hinzu. Für 
Central Europe z.B:
</p>

<pre>date.timezone = Europe/Berlin
</pre>

<p>
Weitere Timezone Defnitionen finden Sie unter:
<a href="http://php.net/date.timezone" target="_blank">
http://php.net/date.timezone</a> und 
<a href="http://de2.php.net/manual/de/timezones.php" target="_blank">
http://de2.php.net/manual/de/timezones.php</a><br>
</p>

<p>
Sollten Fehler während der Installation aufgetreten sein, finden Sie
Hinweise in /root/egroupware-epl-install.log und unter in /var/log/ befindlichen
Logdateien.
Bitte wenden Sie sich dann gegebenenfalls an unseren Stylite AG Support, um die
Fehlerursache gemeinsam zu beheben.
</p>

<p>
Je nach geplanter Benutzeranzahl Ihrer Installation ist es sinnvoll Anpassungen
an Ihrer MySQL Datenbank vorzunehmen. Details dazu finden Sie im  
Kapitel <a href="#K11">MySQL und PHP Anpassungen</a>.
</p>

<p>
<em>Zurück zum  <a href="#I">Inhaltsverzeichnis</a></em>
</p>

<a id="K9"><h3>Das Post-Install Script</h3></a>

<p>
Bei der bisher beschriebenen Paketinstallation über das Stylite Repository
werden zum Ende hin Konfigurationen der EGroupware mittels Programm vorgenommen,
die bei einer manuellen Installation mit dem EGroupware-Setup gemacht werden.
</p>

<p>
Das post_install.php Script übernimmt diese Funktionen.
Es liegt in:
</p>

<pre>/usr/share/egroupware/doc/rpm-build/post_install.php
</pre>

<p>
Die im nachfolgenden aufgeführten Parameter lassen sich vor der Paketinstallation
mit yum, aptitude bzw. zypper in eine Umgebungsvariable EGW_POST_INSTALL mit export setzten.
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
Beispiele für die Verwendung von EGW_POST_INSTALL:
</p>

<pre>EGW_POST_INSTALL='--db_root_pw geheim --db_root root' yum install egroupware-epl

export EGW_POST_INSTALL='--db_port 5432 --db_type=postgres --db_host=localhost'
aptitude install egroupware-epl

/usr/share/egroupware/doc/rpm-build/post_install.php --distro=rh --start_db /usr/sbin/service mysql
</pre>

<p>
<em>Zurück zum  <a href="#I">Inhaltsverzeichnis</a></em>
</p>

<a id="K10"><h3>Einbinden von Samba/CIFS Verzeichnissen in den EGroupware Dateimanager</h3></a>

<p>
<em>Voraussetzungen</em>
</p>

<p>
Wenn nicht schon geschehen, installieren Sie die Pakete php-ldap und
php-pecl-smbcw (zusätzlich notwendige Pakete werden 
über die Paketabhängigkeiten mitinstalliert).
</p>

<p>
Bitte beachten Sie, dass die Paketnamen je nach Distribution und PHP Version von
den angegebenen Namen abweichen können. Nutzen Sie die search/list Option
Ihres Distributions-Installers, falls die Pakete unter dem gelisteten
Namen nicht gefunden werden.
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
<em>Verzeichnisse einbinden</em>
</p>

<p>
Nachdem die notwendigen Pakete wie unter „Voraussetzungen“ beschrieben 
auf dem System installiert sind, wie folgt in einer Terminal-Sitzung
vorgehen:
</p>
<p>
unter Samba 3
</p>
<pre>cd /usr/share/egroupware/

Folgender Befehl in einer Zeile zum mounten der Eigenen Dateien:

filemanager/cli.php mount --user root_admin --password &lt;pw einsetzen&gt; 'smb://$user:$pass@&lt;samba-server&gt;/$user' '/EigeneDateien'

Analog kann auch ein gemeinsames Datenverzeichnis eingebunden werden:

filemanager/cli.php mount --user root_admin --password &lt;pw einsetzen&gt; 'smb://$user:$pass@&lt;samba-server&gt;/daten' '/daten'

Anmerkung: 
der „root_admin” ist der setup admin User mit dem zwingenden Vorsatz root_

in smb://...&lt;samba-server&gt;/$user steht das $user für das Verzeichnis das gemounted werden soll 
(meistens das User Home Share) – das darauf folgende mit „blank” getrennte „Verzeichnis” ist 
das EGroupware Verzeichnis in das das Samba-Verzeichnis eingebunden werden soll.
</pre>

<p>
unter Samba 4
</p>

<pre>Unter Samba 4 muss die Domäne vorangestellt werden:
smb://domain\$user:$pass@host/share

z.B: 
filemanager/cli.php mount --user root_admin --password &lt;pw einsetzen&gt; 'smb://domain\$user:$pass@&lt;samba-server&gt;/$user' '/EigeneDateien'

</pre>

<pre>Der Aufruf von
filemanager/cli.php
ohne Optionen zeigt Ihnen alle verfügbaren Optionen des Befehls.
</pre>

<p>
Die mit smb://&lt;samba_server&gt;/&lt;Verzeichnis&gt; eingebundenen Verzeichnisse 
und das EGroupware Zielverzeichnis werden in der EGroupware Datenbank 
gespeichert und bei jedem Zugriff mit Benutzer und Passwort aus der 
EGroupware Sitzung gemounted.
</p>

<p>
<em>Verbindungstests bei Problemen</em>
</p>

<p>
Mit den oben genannten Paketinstallationen ist auch das Programm „smbclient” enthalten. 
Mit diesem Programm lassen sich Verbindungstests im Problemfall durchführen.
</p>

<pre>Ein Beispiel:

Der Beispiel-Sambaserver hat die IP = 192.168.48.12
 
Das share auf das Zugegriffen werden soll: files

Ein Beispiel-Benutzer die Userid = karl  und das Passwort = xab

(Im Test bitte mit Ihren Server/Benutzerdaten ersetzen)

dann lautet ein connect mit dem smbclient auf der Befehlszeile:
smbclient -I 192.168.48.12 -U karl \\\\192.168.48.12\\files
oder:
smbclient //192.168.48.12/files -U karl

durch hinzufügen der Option -d 4 erhalten Sie ausführlichere Debugmeldungen:
smbclient -I 192.168.48.12 -U karl \\\\192.168.48.12\\files -d 4
smbclient //192.168.48.12/files -U karl -d 4

Mit: 
smbclient --list=192.168.48.12 --user=karl

erhalten Sie ausführlichere Informationen über Ihren Samba wie Shares und Workgroups.

Bei erfolgreichem Verbindungsaufbau sollten Sie einen Prompt mit der Aufforderung zur 
Passworteingabe erhalten und den Inhalt von „files” mit „dir” 
abfragen können.
Im Fehlerfall mit dem Hinzufügen der Option „-d 4” die Debugmeldungen 
anzeigen lassen und entsprechend nach der Ursache des nicht funktionierenden 
Verbindungsaufbaues suchen (Netzwerk, Firewall, samba service name usw.).
</pre>

<p>
<em>Zurück zum  <a href="#I">Inhaltsverzeichnis</a></em>
</p>


<a id="K11"><h3>MySQL und PHP Anpassungen</h3></a>

<p>
Für MySQL bzw. MariaDB gibt es vorgebene Beispielkonfigurationen der my.cnf
bzw. bei MariaDB server.cnf im /usr/share/ Verzeichnisbaum. Am einfachsten suchen
sie im /usr/share Verzeichnis mit find nach my\*.cnf um diese zu finden.
</p>

<pre>find /usr/share -name my\*.cnf
</pre>

<p>
Kopieren Sie die für Ihre Betriebsgrösse passendste Datei in das /etc
Verzeichnis als my.cnf bzw. server.cnf anstelle der im /etc Verzeichnisbaum
befindlichen my.cnf bzw server.cnf. Als meist optimal empfehlen wir die my-huge.cnf.
</p>

<p>
Wenn Sie die Datenbank nicht von bereits anderen Servern in Ihrem Netzwerk ansprechen,
sollten Sie aus Sicherheitsgründen das Kommentarzeichen # der Variable
skip-networking entfernen.
Ebenfalls sollten sie den Parameter <em>log_bin</em> auf Kommentar setzen, oder
das Binary Logging auf 5 Tage begrenzen <em>expire_logs_days = 5</em>.
Nach Ihren Änderungen und Anpassungen müssen
Sie den Datenbankserver neu starten (z.B. /etc/init.d/mysqld restart). 
</p>

<p>
In der php.ini und der egroupware.conf im /etc Verzeichnisbaum können wie die
schon angesprochene Zeitzone noch andere Parameter-Werte an Ihre Bedürfnisse 
angepasst werden. Folgende Parameter-Werte sind anzupassen bzw. zu erhöhen:
(Im Zweifel einfach ausprobieren; bitte beachten, dass nach Änderungen an
diesen Dateien der Webserver restartet bzw. reloaded werden muss, damit sie 
wirksam werden.) 
</p>

<pre>php_value max_execution_time 90
php_value memory_limit 128M
php_value session.gc_maxlifetime 14400
php_value upload_max_filesize 64M
php_value post_max_size 65M
</pre>

<p>
Die beiden Werte, die Sie meistens anpassen dürften sind:
</p> 

<p>
php_value upload_max_filesize bestimmt die hochladbare Größe von 
Dateien als Verknüpfung bzw. im Dateimanager.
</p>

<p>
php_value session.gc_maxlifetime bestimmt die Dauer in Sekunden nach der bei 
Untätigkeit die Session beendet wird.
</p>


<p>
<em>Zurück zum  <a href="#I">Inhaltsverzeichnis</a></em>
</p>

<a id="K12"><h3>SSL (https) Zugang zu Ihrer EGroupware einrichten</h3></a>

<p>
Greifen Sie von Extern über das Web auf Ihre EGroupware zu, sollte dies nur
mit ssl also https verschlüsselt geschehen. Der Port 80 sollte unterbunden
sein und Port 443 als Standard enabled werden - im Apache als auch in der 
Firewall.
</p>

<p>
Ist das Apache Modul mod_ssl installiert ist auch ein rudimentäres 
sogenanntes Root-Sever-Zertifikat in /etc/pki installiert. Dies wird von den 
Browsern allerdings als unsicher eingestuft. Sollte das Sie und Ihre Mitarbeiter nicht
stören kann das im Browser akzeptiert werden und die verschlüsselte 
Verbindung wird aufgebaut. Um dies zu umgehen, kaufen Sie sich bei einem Anbieter 
Ihrer Wahl ein sogenanntes SSL bzw. Wildcard SSL Zertifikat Ihrer Domäne.
</p>

<p>
Dafür benötigen Sie einen Zertifikatsrequest, den Sie wie folgt erstellen
können.
</p>

<p>
Angenommen Ihre Firma heißt IT-Perfect GmbH und befindet sich in Augsburg und Ihre
Domäne it-perfect.de, dann erstellen Sie den Zertifikatsrequest wie folgt
auf Ihrem EGroupware Server:
</p>

<p>
einfaches SSL (ihre EGroupware URL ist: https://egroupware.it-perfect.de/egroupware):
</p>

<pre>openssl req -new -newkey rsa:2048 -nodes -sha256 -out egroupware_it-perfect_de.csr \
-keyout egroupware_it-perfect_de.key \
-subj "/C=DE/ST=Bayern/L=Augsburg/O=IT-perfect GmbH/CN=egroupware.it-perfect.de"
</pre>

<p>
Wildcard SSL:
</p>

<pre>openssl req -new -newkey rsa:2048 -nodes -sha256 -out star_it-perfect_de.csr \
-keyout star_it-perfect_de.key \
-subj "/C=DE/ST=Bayern/L=Augsburg/O=IT-perfect GmbH/CN=*.it-perfect.de"
</pre>

<p>
Den Inhalt der Datei egroupware_it-perfect_de.csr bzw. star_it-perfect_de.csr
kopieren Sie dann beim Kauf in das Feld für den Zertifikatsrequest.
</p>

<p>
Nachdem Ihre Identität bzw. Sie als Domäneninhaber durch den 
Zertifikatsverkäufer bestätigt wurde und der Kauf zustande gekommen ist,
erhalten Sie eine Zertifikatsdatei und ein sogenanntes Root bzw. Intermediate-Zertifikat
zugeschickt. Diese Dateien mit der Endung .crt  oder auch .pem kopieren Sie in das
Verzeichnis in dem auch Ihre vorher erstellten .csr und .key Dateien sind. Dann
erstellen Sie mit folgendem Befehl eine sogannte .pem Datei aus .key und .crt:
</p>

<pre>cat egroupware_it-perfect_de.key egroupware_it-perfect_de.crt &gt;&gt; egroupware_it-perfect_de.pem
</pre>

<p>
Jetzt bleibt nur noch in der /etc/httpd/conf.d/ssl_conf Datei die entsprechenden
Pfade Ihrer Dateien einzutragen und den Apache Webserver zu restarten. z.B:
</p>

<pre>SSLCertificateFile /&lt;ihr Pfad zu den Dateien&gt;/egroupware_it-perfect_de.pem
# hier nachfolgend das IntermediateCA Zertifikat Ihres Ausstellers 
SSLCertificateChainFile /&lt;ihr Pfad zu den Dateien&gt;/CA.crt
</pre>

<p>
Nun sollte in Ihrem Browser die Information des Zertifikat-Ausstellers anzeigbar
und akzeptiert sein.
</p>


<p>
<em>Zurück zum  <a href="#I">Inhaltsverzeichnis</a></em>
</p>

<a id="K13"><h3>Aktualisierung Ihrer Installation</h3></a>

<p>
Aus Sicherheitsgründen sollten Security Patches regelmäßig eingespielt
werden. Wir empfehlen ein Update einmal pro Woche durchzuführen.
</p>

<p>
Unter RedHat und CentOS:
</p>

<p>
Manuelles Update:
</p>

<pre>yum update
</pre>

<p>
Automatisches Update:
</p>
<p>
Das Paket yum-updatesd bzw. yum-cron muss installiert sein.
</p><p>
In /etc/yum/yum-updatesd.conf ändert man <em>do_update=no</em> zu <em>do_update=yes</em>.
Anschliessend yum-updatesd neustarten mit:	service yum-updatesd restart bzw. 
/etc/init.d/yum-updatesd restart.
</p>
<p>
Eine Beschreibung für yum-cron finden Sie unter: 
<a href="http://man7.org/linux/man-pages/man8/yum-cron.8.html" target="_blank">
http://man7.org/linux/man-pages/man8/yum-cron.8.html</a>
</p>

<p>
Unter SuSE:
</p>

<p>
Manuelles Update:
</p>

<pre>zypper update
</pre>

<p>
Automatisches Update:
In Yast unter dem Punkt <em>online update configuration</em> konfigurieren.
</p>

<p>
Unter Debian und Ubuntu:
</p>

<p>
Manuelles Update:
</p>

<pre>aptitude update; aptitude safe-upgrade;
</pre>

<p>
Automatisches Update:
Per Cron Script oder cron-apt; siehe auch: 
<a href="http://wiki.ubuntuusers.de/Aktualisierungen/Konfiguration?redirect=no" target="_blank">
http://wiki.ubuntuusers.de/Aktualisierungen/Konfiguration?redirect=no</a> 
oder
<a href="http://wiki.ubuntuusers.de/cron-apt" target="_blank">
http://wiki.ubuntuusers.de/cron-apt</a> 
</p>

<p>
<em>Zurück zum  <a href="#I">Inhaltsverzeichnis</a></em>
</p>

<a id="K14"><h3>Lizenz aktivieren</h3></a>

<p>
Ab der Stylite EGroupware EPL Version 14 wurde ein Lizenzsystem eingeführt.
</p>

<p>
Mit dem Kauf Ihrer Stylite EGroupware EPL haben Sie eine Lizenz
für eine bestimmte Anzahl an Benutzern erworben.
</p>

<p>
Damit Sie in Ihrer EGroupware EPL Benutzer hinzufügen können, 
müssen Sie Ihre Lizenz aktivieren.
</p>

<p>
Sie aktivieren Ihre Lizenz wie folgt:
</p>

<ul>
	<li>melden Sie sich in der EGroupware mit dem Administrationsbenutzer 
	    an; bei einer Standardinstallation ist das der sysop Benutzer</li>
	<li>wählen Sie das Modul Admin aus</li>
	<li>im linken Feld unterhalb Admin mit Klicken auf das Pluszeichen 
	    die Liste Anwendungen öffnen</li>
	<li>ein weiterer Klick auf das Plus von EPL-Funktionen zeigt Ihnen 
	    den Listenpunkt Lizenzschlüssel; 
	    diesen durch Anklicken auswählen</li>
	<li>im rechten Fenster wird nun die Lizenzverwaltung angezeigt</li>
	<li>in den oberen Feldern bei Benutzername und Passwort, den Benutzer und 
	    das Passwort Ihres MyStylite Benutzers eintragen und speichern</li>
	<li>damit ist Ihre Lizenz aktiv</li>
</ul>


<hr>

<p>
<em>Zurück zum  <a href="#I">Inhaltsverzeichnis</a></em>
</p>


<hr>
<h5>Ende des Dokuments</h5>
<hr>