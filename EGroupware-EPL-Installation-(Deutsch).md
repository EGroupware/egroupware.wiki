> [Wiki](Home) ▸ [Installation instructions](installation-instructions) ▸ **EGroupware EPL Installation**

Inhalt
======

*   [Kurzübersicht](#kurzübersicht)
*   [Der EGroupware EPL Downloadserver](#der-egroupware-epl-downloadserver)
*   [Was muss ich bei einer bereits vorhandenen EGroupware Installation sichern](#was-muss-ich-bei-einer-bereits-vorhandenen-egroupware-installation-sichern)
*   [Die EGroupware EPL Installation über die Pakete aus unserem Repository](#die-egroupware-epl-installation-%C3%BCber-die-pakete-aus-unserem-repository)

  *   [RedHat und CentOS](#redhat-und-centos)
  *   [SuSE (SLES und OpenSuSE)](#suse-sles-und-opensuse)
  *   [Debian](#debian)
  *   [Ubuntu](#ubuntu)

*   [Das Post-Install Script](#das-post-install-script)
*   [Einbinden von Samba/CIFS Verzeichnissen in den EGroupware Dateimanager](#einbinden-von-sambacifs-verzeichnissen-in-den-egroupware-dateimanager)
*   [MySQL und PHP Anpassungen](#mysql-und-php-anpassungen)
*   [SSL (https) Zugang zu Ihrer EGroupware einrichten](#ssl-https-zugang-zu-ihrer-egroupware-einrichten)
*   [Aktualisierung Ihrer Installation](#aktualisierung-ihrer-installation)
*   [Lizenz aktivieren](#lizenz-aktivieren)

* * *

<a id="K1">

### Kurzübersicht

</a>

Die Anwendung EGroupware wird von einem zentralen Webserver nach außen präsentiert. Als „Client” des Anwenders dient ein Standard Webbrowser. Damit ist die Anwendung EGroupware universell verfügbar.

Als Datenspeicher wird eine SQL-Datenbank und das Dateisystem des Webservers genutzt.

Die EGroupware selbst besteht aus php-, javascript-, html- und css-Programmcode, das in einem Verzeichnis im Dateisystem installiert wird. Bei einer Standardinstallation ist es das Verzeichnis _/usr/share/egroupware/_.

Eine Installation der EGroupware besteht aus folgenden Arbeitsschritten:

*   Bereitstellen eines Servers mit Betriebssystem - vorzugsweise Linux
*   Installation einer Webserversoftware wie z.B. apache (httpd)
*   Installation der Scriptsprache „php” mit den Erweiterungen „pear” und „pecl”
*   Installation einer SQL Datenbanksoftware
*   Installation der EGroupware Software
*   Konfiguration des Webservers, der Scriptsprache „php” und des Datenbankservers
*   erstellen der EGroupware Datenbank und deren Tabellen und das Ausführen der weiteren EGroupware „Setup” Schritte
*   ab EGroupware EPL Version 14 aktivieren Ihrer Lizenz

Mit dem Bereitstellen der EGroupware EPL Paket Distribution für Linux auf unserem Downloadserver vereinfacht sich dieser Prozess auf folgende Schritte:

*   Bereitstellen eines Linux Servers - hier genügt jetzt das von vielen Distributionen bereitgestellte minimal Installationsmedium
*   Hinzufügen des EGroupware EPL Downloadserver Paketpfades der jeweiligen Linux Distribution in den Repository-Daten des jeweiligen Linux Distributionsinstallers
*   ein Update/Install mit dem jeweiligen Distributionsinstaller; es werden mit der EGroupware Software auch alle benötigten Zusatzpakete installiert
*   eventuell Anwenderwünschen folgend von der Standardinstallation abweichende Konfigurationsanpassungen

Der Support der EGroupware GmbH steht Ihnen für Fragen zur Installation jederzeit zur Verfügung. Bitte wenden Sie sich an uns sollten Ihre Installationswünsche von dem hier beschriebenen Standard abweichen.

<a id="K2">

### Der EGroupware EPL Downloadserver

</a>

Mit dem Erwerb der EGroupware EPL wurden Ihnen die Zugangsdaten zum EGroupware EPL Downloadserver unter „EPL Software Repository” mitgeteilt. Auf dem Downloadserver finden Sie die verfügbaren Repository Pakete unter: [http://download.egroupware.org/repos/stylite-epl/](http://download.egroupware.org/repos/stylite-epl/).

Bitte prüfen Sie gegebenenfalls an dieser Stelle ob für Ihre Linux Version ein Paket verfügbar ist. Wir bemühen uns innerhalb 1-2 Wochen nach Neuerscheinen eines Linux Distributionsrelease ein entsprechendes Paket verfügbar zu machen.

<a id="K3">

### Was muss ich bei einer bereits vorhandenen EGroupware Installation sichern

</a>

Bevor Sie bei einer vorhanden EGroupware Installation mit der Installation beginnen, sollten Sie folgendes sichern:

*   den EGroupware Datenbank Inhalt
*   das „Files” und „Backup” Verzeichnis auf dem Dateisystem

Die Datenbanksicherung können Sie am einfachsten in der EGroupware als Benutzer mit Administrator-Rechten unter dem Modul „Admin” - „DB Datensicherung und Wiederherstellung” machen; den gleichen Punkt finden Sie aber auch im EGroupware Setup. Die Datenbanksicherung wird im Dateisystem unter „Backup” (/<Pfad des Datensicherungsverzeichnis>/backup/) abgelegt. Die zu sichernden Verzeichnispfade finden Sie in Ihrem EGroupware Setup unter „Gegenwärtige Konfiguration überarbeiten”:

*   „Vollständiger Pfad für Benutzer und Gruppendateien”
*   „Vollständiger Pfad für das Datensicherungsverzeichnis”

Der Standard Pfad der zu sichernden Verzeichnisse im Dateisystem ist: /var/lib/egroupware/

Nach der Installation müssen Sie in das EGroupware setup, um die vorhandenen Datenbanktabellen auf die neue Version zu migrieren. Ihr bisheriges Egroupware Datenbank Passwort können Sie dazu in der /var/lib/egroupware/header.inc.php eintragen. Die Variablen heissen: db_user und db_pass.

<a id="K4">

### Die EGroupware EPL Installation über die Pakete aus unserem Repository

</a>

Bei allen Distributionen sind die Installationsschritte als Benutzer _root_ mit den dazugehörenden Rechten auszuführen.

Bitte beachten Sie, dass Ihr Netzwerk für http/80, https/443 bzw. Ihre Firewall entsprechend für diesen Server eingerichtet wird.

Hilfe zu den benutzten Befehlen erhalten Sie auch auf Ihrem System über die sogenannten Manual-Pages mit dem Aufruf _man Befehlsname_ oder auch in dem Sie den Befehl mit der Option _-h_ bzw. _--help_ aufrufen. Meistens wird Ihnen auch eine sogenannte Gebrauchsangabe (usage) gegeben, wenn Sie den Befehl ohne Optionen und anderen Angaben eingeben.

_Zurück zum [Inhaltsverzeichnis](#inhalt)_

<a id="K5">

#### RedHat und CentOS

</a>

<table border="1">

<tbody>

<tr>

<td>Commandline Installer:</td>

<td>yum (rpm)</td>

</tr>

</tbody>

</table>

Verfügbare Versionen:

<table border="1">

<tbody>

<tr>

<td>für alle RedHat und CentOS 6.x :</td>

<td>RHEL_6</td>

</tr>

<tr>

<td>für alle RedHat und CentOS 7.x :</td>

<td>RHEL_7</td>

</tr>

</tbody>

</table>

Besonderheit RedHat und CentOS: SE-Linux

SE-Linux enforced kann zu Problemen führen bei den Berechtigungen auf Verzeichnispfade, die für den Webserver und die MySQL Datenbank im Zugriff sein müssen. Es schadet aber nicht für die Installation das SE-Linux auszuschalten und die Zugriffsberechtigungen später zu setzen. Für die EGroupware Standardverzeichnisse werden Sie bei der Installation gesetzt. SE-Linux wird ausgeschaltet, indem in der /etc/selinux/config die Variable SELINUX=enforcing auf SELINUX=disabled gesetzt wird. Diese Änderung wird nur nach einem Neustart/Reboot des Systems wirksam!

Bitte informieren Sie sich auf: [http://wiki.centos.org/HowTos/SELinux](http://wiki.centos.org/HowTos/SELinux) über die Funktionsweise und das Wie von SE-Linux.

_Bitte beachten:_ für CentOS 7 und RedHat 7 unterscheidet sich die Installation ab dem 2\. Schritt von der Installation der Vorgänger-Versionen. Mit RedHat7 / CentOS7 wurde der Wechsel von SysVinit zu Systemd gemacht. Das bedeutet eine Umstellung des Startup Systems - bitte informieren Sie sich entspechend auf den Redhat Dokumentationsseiten zu systemd. [https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/System_Administrators_Guide/chap-Managing_Services_with_systemd.html](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/System_Administrators_Guide/chap-Managing_Services_with_systemd.html)

_Schritt 1 - alle Versionen:_

Einrichten des EGroupware EPL Repository.

Wechseln Sie in das Verzeichnis /etc/yum.repos.d/

<pre>cd /etc/yum.repos.d/
</pre>

und legen Sie die Datei egroupware-epl.repo

<pre>vi egroupware-epl.repo
</pre>

mit folgendem Inhalt an:

<pre>[egroupware-epl]
name=EGroupware EPL (RHEL_VERSION)
type=rpm-md
baseurl=http://USER:PASWORT@download.egroupware.org/repos/stylite-epl/VERSION/
gpgkey=http://USER:PASSWORT@download.egroupware.org/repos/stylite-epl/VERSION/repodata/repomd.xml.key
gpgcheck=1
enabled=1
</pre>

Ersetzen Sie USER und PASSWORT mit Ihren Download Zugangsdaten und VERSION mit Ihrer RedHat, CentOS Version, z.B:

<pre>[egroupware-epl]
name=EGroupware EPL (RHEL_7)
type=rpm-md
baseurl=http://peter:geheim@download.egroupware.org/repos/stylite-epl/RHEL_7/
gpgkey=http://peter:geheim@download.egroupware.org/repos/stylite-epl/RHEL_7/repodata/repomd.xml.key
gpgcheck=1
enabled=1
</pre>

Die Datei speichern.

_Schritt 2- Installation RedHat6 - CentOS6:_

Installation der IUS Repositories:

Wechseln Sie in das root home Verzeichnis:

<pre>cd /root
</pre>

Holen Sie sich mit wget die Installations-rpm Dateien: (Achtung: haben Sie CentOS als Minimal Installation installiert müssen Sie das Paket wget nachinstallieren)

<pre>yum install wget
</pre>

Für 32 Bit Rechner und die RHEL6 / CentOS6 Version:

<pre>wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/i386/ius-release-1.0-14.ius.el6.noarch.rpm
wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/i386/epel-release-6-5.noarch.rpm
wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/i386/yum-plugin-replace-0.2.7-1.ius.el6.noarch.rpm
</pre>

Für 64 Bit Rechner und die RHEL6 / CentOS6 Version:

<pre>wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/x86_64/ius-release-1.0-14.ius.el6.noarch.rpm
wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/x86_64/epel-release-6-5.noarch.rpm
wget http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/x86_64/yum-plugin-replace-0.2.7-1.ius.el6.noarch.rpm
</pre>

Sollten Fehler beim Download auftreten, z.B: not found, prüfen Sie bitte auf den Webseiten, ob eine neuere Version bereitgestellt wurde.

[http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/i386/](http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/i386/)  
[http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/x86_64/](http://dl.iuscommunity.org/pub/ius/stable/Redhat/6/x86_64/)  

Nach erfolgreichem wget download sind die rpm's jetzt im /root/ Verzeichnis. Die IUS Repositories werden jetzt wie folgt in das /etc/yum.repos.d/ installiert:

<pre>rpm -i epel-release*.rpm
rpm -i ius-release*.rpm
rpm -i yum-plugin*
</pre>

_Schritt 2 - Installation RedHat7 - CentOS7:_

Installation des epel-release Repositories vom Fedora-Projekt:

Wechseln Sie in das root home Verzeichnis:

<pre>cd /root
</pre>

Holen Sie sich mit wget die Installations-rpm Datei: (Achtung: haben Sie CentOS als Minimal Installation installiert müssen Sie das Paket wget nachinstallieren)

<pre>yum install wget
</pre>

<pre>wget http://dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-8.noarch.rpm
</pre>

Sollten Fehler beim Download auftreten, z.B: not found, prüfen Sie bitte auf der Webseite, ob eine neuere Version bereitgestellt wurde.

[http://dl.fedoraproject.org/pub/epel/7/x86_64/e/](http://dl.fedoraproject.org/pub/epel/7/x86_64/e/)  

Nach erfolgreichem wget download is das rpm jetzt im /root/ Verzeichnis. Das epel Repository wird jetzt wie folgt in das /etc/yum.repos.d/ installiert:

<pre>rpm -ivh epel-release-7-8.noarch.rpm
</pre>

_Schritt 3 - Installation RedHat6 - CentOS6:_

Nun erfolgt die eigentliche Installation der benötigten Software-Komponenten und der EGroupware. Setzten Sie die $LANG Variable für Ihre Sprache auf den entsprechenden Wert.

<pre>export LANG=de
</pre>

Püfen Sie, ob auf Ihrem Server bereits eine php Version installiert ist mit:

<pre>php -v
</pre>

Als Ergebnis bekommen Sie entweder die installierte php Version angezeigt oder die Meldung: not found.

Sollten Sie auf Ihrem Server bereits eine php Version installiert haben, ersetzen Sie diese mit der php54 IUS Version:

<pre>yum replace php --replace-with php70u
</pre>

Haben Sie noch kein php installiert, installieren Sie es mit:

<pre>yum install php70u
</pre>

Nach erfolgter Installation von php, setzen Sie für php die Zeitzone. Zunächst suchen Sie die Datei php.ini im Verzeichnis /etc.

<pre>find /etc -name php.ini
</pre>

Editieren Sie die php.ini Datei und fügen Sie die Variable _date.timezone_ in dem entsprechenden Abschnitt der timezone Definitionen hinzu. Für Central Europe z.B:

<pre>date.timezone = Europe/Berlin
</pre>

Weitere Timezone Defnitionen finden Sie unter: [http://php.net/date.timezone](http://php.net/date.timezone) und [http://de2.php.net/manual/de/timezones.php](http://de2.php.net/manual/de/timezones.php)  

Installieren Sie jetz MySQL Server, die benötigten php Zusatzpakete und EGroupware mit den folgenden Befehlen in der angegebenen Reihenfolge:

<pre>yum install mysql-server
yum install php70u-pecl-apc
yum install php70u-ldap
yum install egroupware-epl
</pre>

_Schritt 3 - Installation RedHat7 - CentOS7:_

Nun erfolgt die eigentliche Installation der benötigten Software-Komponenten und der EGroupware. Setzten Sie die $LANG Variable für Ihre Sprache auf den entsprechenden Wert.

<pre>export LANG=de
</pre>

Püfen Sie, ob auf Ihrem Server bereits eine php Version installiert ist mit:

<pre>php -v
</pre>

Als Ergebnis bekommen Sie entweder die installierte php Version angezeigt oder die Meldung: not found.

Ist bereits php installiert wird die Zeitzone wie folgt gesetzt.

<pre>find /etc -name php.ini
</pre>

Editieren Sie die php.ini Datei und fügen Sie die Variable _date.timezone_ in dem entsprechenden Abschnitt der timezone Definitionen hinzu. Für Central Europe z.B:

<pre>date.timezone = Europe/Berlin
</pre>

Weitere Timezone Definitionen finden Sie unter: [http://php.net/date.timezone](http://php.net/date.timezone) und [http://de2.php.net/manual/de/timezones.php](http://de2.php.net/manual/de/timezones.php)  

Sollten Sie keine php Version installiert haben, setzten Sie die _date.timezone_ für php nach dem erfolgreichen Ausführen der Datenbank und EGroupware EPL Installation.

Damit die Zeitzone erkannt wird ist ein Webserver Restart erforderlich:

<pre>systemctl restart httpd
</pre>

Installieren Sie jetzt MySQL Server und EGroupware in der angegebenen Reihenfolge (PHP, Pear, Pecl und der Webserver werden mit der EGroupware automatisch per definierten Abhängigkeiten mit installiert):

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

Damit Ihre EGroupware über den Browser erreichbar ist setzten Sie die Ports 80/443 in der Firewall entsprechend Ihres Netzwerk-Setups.

Als Beispiel:

<pre>firewall-cmd --zone=dmz --add-port=80/tcp --permanent
firewall-cmd --zone=public --add-port=80/tcp --permanent
firewall-cmd --zone=dmz --add-port=443/tcp --permanent
firewall-cmd --zone=public --add-port=443/tcp --permanent
firewall-cmd --reload
</pre>

Damit die Services auch beim Booten des Systems gestartet werden, müssen sie noch wie folgt enabled werden:

<pre>systemctl enable mariadb
systemctl enable httpd
</pre>

_Alle Versionen_

In der Datei /root/egroupware-epl-install.log stehen jetzt am Ende nach erfolgreicher Installation die Logindaten Ihrer EGroupware.

Sollten Fehler während der Installation aufgetreten sein, finden Sie Hinweise in /root/egroupware-epl-install.log und in /var/log/yum.log. Bitte wenden Sie sich dann gegebenenfalls an den Support der EGroupware GmbH, um die Fehlerursache gemeinsam zu beheben.

Je nach geplanter Benutzeranzahl Ihrer Installation ist es sinnvoll Anpassungen an Ihrer MySQL Datenbank vorzunehmen. Details dazu finden Sie im Kapitel [MySQL und PHP Anpassungen](#K11).

_Zurück zum [Inhaltsverzeichnis](#inhalt)_

<a id="K6">

#### SuSE (SLES und OpenSuSE)

</a>

<table border="1">

<tbody>

<tr>

<td>Commandline Installer:</td>

<td>zypper</td>

</tr>

</tbody>

</table>

Verfügbare Versionen:

<table border="1">

<tbody>

<tr>

<td>für OpenSuSE 13.1 :</td>

<td>openSUSE_13.1</td>

</tr>

<tr>

<td>für OpenSuSE 13.2 :</td>

<td>openSUSE_13.2</td>

</tr>

<tr>

<td>für SLES 12 :</td>

<td>SLE_12</td>

</tr>

</tbody>

</table>

#### Installation OpenSUSE

_Schritt 1:_

Einrichten des benötigten EGroupware EPL Repository.

Wechseln Sie in das Verzeichnis /etc/zypp/repos.d/

<pre>cd /etc/zypp/repos.d/
</pre>

und legen Sie die Datei egroupware-epl.repo

<pre>vi egroupware-epl.repo
</pre>

mit folgendem Inhalt an:

<pre>[egroupware-epl]
name=EGroupware EPL (openSUSE VERSION)
type=rpm-md
baseurl=http://USER:PASWORT@download.egroupware.org/repos/stylite-epl/VERSION/
gpgkey=http://USER:PASSWORT@download.egroupware.org/repos/stylite-epl/VERSION/repodata/repomd.xml.key
gpgcheck=1
enabled=1
autorefresh=1
</pre>

Ersetzen Sie USER und PASSWORT mit Ihren Download Zugangsdaten und VERSION mit Ihrer openSUSE Version, z.B:

<pre>[egroupware-epl]
name=EGroupware EPL (openSUSE 13.2)
type=rpm-md
baseurl=http://peter:geheim@download.egroupware.org/repos/stylite-epl/openSUSE_13.2/
gpgkey=http://peter:geheim@download.egroupware.org/repos/stylite-epl/openSUSE_13.2/repodata/repomd.xml.key
gpgcheck=1
enabled=1
autorefresh=1
</pre>

Die Datei speichern.

_Schritt 2:_

Installation MySQL und EGroupware

Setzten Sie die $LANG Variable für Ihre Sprache auf den entsprechenden Wert.

<pre>export LANG=de
</pre>

Püfen Sie, ob auf Ihrem Server bereits eine php Version installiert ist mit:

<pre>php -v
</pre>

Als Ergebnis bekommen Sie entweder die installierte php Version angezeigt oder die Meldung: not found.

Sollte eine php Version installiert sein, setzen Sie für php die Zeitzone. Zunächst suchen Sie die Datei php.ini im Verzeichnis /etc.

<pre>find /etc -name php.ini
</pre>

Editieren Sie die php.ini Datei und fügen Sie die Variable _date.timezone_ in dem entsprechenden Abschnitt der timezone Definitionen hinzu. Für Central Europe z.B:

<pre>date.timezone = Europe/Berlin
</pre>

Weitere Timezone Definitionen finden Sie unter: [http://php.net/date.timezone](http://php.net/date.timezone) und [http://de2.php.net/manual/de/timezones.php](http://de2.php.net/manual/de/timezones.php)  

Sollten Sie keine php Version installiert haben, setzten Sie die _date.timezone_ für php nach dem erfolgreichen Ausführen der Datenbank und EGroupware EPL Installation.

Folgenden Befehl zur Installation des Datenbankservers und der EGroupware EPL ausführen:

<pre>zypper install mariadb egroupware-epl
</pre>

_Alle Versionen_

In der Datei /root/egroupware-epl-install.log stehen jetzt am Ende nach erfolgreicher Installation die Logindaten Ihrer EGroupware.

Sollten Fehler während der Installation aufgetreten sein, finden Sie Hinweise in /root/egroupware-epl-install.log und unter in /var/log/ befindlichen Logdateien. Bitte wenden Sie sich dann gegebenenfalls an den Support der EGroupware GmbH, um die Fehlerursache gemeinsam zu beheben.

Je nach geplanter Benutzeranzahl Ihrer Installation ist es sinnvoll Anpassungen an Ihrer MySQL Datenbank vorzunehmen. Details dazu finden Sie im Kapitel [MySQL und PHP Anpassungen](#K11).

#### Installation SLES

_Schritt 1:_

Einrichten des benötigten EGroupware EPL Repository.

Wechseln Sie in das Verzeichnis /etc/zypp/repos.d/

<pre>cd /etc/zypp/repos.d/
</pre>

und legen Sie die Datei egroupware-epl.repo

<pre>vi egroupware-epl.repo
</pre>

mit folgendem Inhalt an:

<pre>[egroupware-epl]
name=EGroupware EPL (SLE VERSION)
type=rpm-md
baseurl=http://USER:PASWORT@download.egroupware.org/repos/stylite-epl/VERSION/
gpgkey=http://USER:PASSWORT@download.egroupware.org/repos/stylite-epl/VERSION/repodata/repomd.xml.key
gpgcheck=1
enabled=1
autorefresh=1
</pre>

Ersetzen Sie USER und PASSWORT mit Ihren Download Zugangsdaten und VERSION mit Ihrer SLES Version, z.B:

<pre>[egroupware-epl]
name=EGroupware EPL (SLE 12)
type=rpm-md
baseurl=http://peter:geheim@download.egroupware.org/repos/stylite-epl/SLE_12/
gpgkey=http://peter:geheim@download.egroupware.org/repos/stylite-epl/SLE_12/repodata/repomd.xml.key
gpgcheck=1
enabled=1
autorefresh=1
</pre>

Die Datei speichern.

_Schritt 2:_

Installation MySQL und EGroupware

Setzten Sie die $LANG Variable für Ihre Sprache auf den entsprechenden Wert.

<pre>export LANG=de
</pre>

Prüfen Sie, ob auf Ihrem Server bereits eine php Version installiert ist mit:

<pre>php -v
</pre>

Als Ergebnis bekommen Sie entweder die installierte php Version angezeigt oder die Meldung: not found.

Sollte eine php Version installiert sein, setzen Sie für php die Zeitzone. Zunächst suchen Sie die Datei php.ini im Verzeichnis /etc.

<pre>find /etc -name php.ini
</pre>

Editieren Sie die php.ini Datei und fügen Sie die Variable _date.timezone_ in dem entsprechenden Abschnitt der timezone Definitionen hinzu. Für Central Europe z.B:

<pre>date.timezone = Europe/Berlin
</pre>

Weitere Timezone Definitionen finden Sie unter: [http://php.net/date.timezone](http://php.net/date.timezone) und [http://de2.php.net/manual/de/timezones.php](http://de2.php.net/manual/de/timezones.php)  

Sollten Sie keine php Version installiert haben, setzten Sie die _date.timezone_ für php nach dem erfolgreichen Ausführen der Datenbank und EGroupware EPL Installation.

Folgenden Befehl zur Installation des Datenbankservers und der EGroupware EPL ausführen:

<pre>zypper install php54 mysql egroupware-epl
</pre>

_Alle Versionen_

In der Datei /root/egroupware-epl-install.log stehen jetzt am Ende nach erfolgreicher Installation die Logindaten Ihrer EGroupware.

Sollten Fehler während der Installation aufgetreten sein, finden Sie Hinweise in /root/egroupware-epl-install.log und unter in /var/log/ befindlichen Logdateien. Bitte wenden Sie sich dann gegebenenfalls an den Support der EGroupware GmbH, um die Fehlerursache gemeinsam zu beheben.

Je nach geplanter Benutzeranzahl Ihrer Installation ist es sinnvoll Anpassungen an Ihrer MySQL Datenbank vorzunehmen. Details dazu finden Sie im Kapitel [MySQL und PHP Anpassungen](#K11).

_Zurück zum [Inhaltsverzeichnis](#inhalt)_

<a id="K7">

#### Debian

</a>

<table border="1">

<tbody>

<tr>

<td>Commandline Installer:</td>

<td>apt-get und aptitude</td>

</tr>

</tbody>

</table>

Verfügbare Versionen:

<table border="1">

<tbody>

<tr>

<td>für Debian 7 (Wheezy) :</td>

<td>Debian_7.0</td>

</tr>

<tr>

<td>für Debian 8 (Jessie) :</td>

<td>Debian_8.0</td>

</tr>
<tr>

<td>für Debian 9 (Stretch) :</td>

<td>Debian_9.0</td>

</tr>

</tbody>

</table>

_Schritt 1:_

Einrichten des benötigten EGroupware EPL Repository.

Wechseln Sie in das Verzeichnis /etc/apt/sources.list.d

<pre>cd /etc/apt/sources.list.d/
</pre>

und legen Sie die Datei egroupware-epl.sources.list

<pre>vi egroupware-epl.sources.list
</pre>

mit folgendem Inhalt an:

<pre># EGroupware EPL repository
deb http://USER:PASSWORT@download.egroupware.org/repos/stylite-epl/VERSION/ ./
</pre>

Ersetzten Sie USER und PASSWORT mit Ihren Download Zugangsdaten und VERSION mit Ihrer Debian Version, z.B:

<pre># EGroupware EPL repository
deb http://peter:geheim@download.egroupware.org/repos/stylite-epl/Debian_8.0/ ./
</pre>

Debian 9.0:

<pre># EGroupware EPL repository
deb [trusted=yes] http://peter:geheim@download.egroupware.org/repos/stylite-epl/Debian_9.0/ ./
</pre>
Die Datei speichern.

_Schritt 2:_

Importieren der Download PGP Keys mit folgendem Befehl (bitte USER und PASSWORT mit Ihren Download Zugangsdaten ersetzen):

<pre>wget -O - http://USER:PASSWORT@download.egroupware.org/build%40stylite.de | apt-key add -
</pre>

_Schritt 3:_

Die Repository Informationen auffrischen mit:

<pre>aptitude update
</pre>

Installation des Datenbankservers, Webservers und der EGroupware mit:

<pre>aptitude install mysql-server egroupware-epl apache2-mpm-prefork
</pre>

Während der Installation werden Sie interaktiv dazu aufgefordert die notwendigen Benutzer und Passwörter für den MySQL Server usw. einzugeben; Ist bereits der MySQL Server installiert gewesen, muss das bereits vorhandene MySQL _root_ Passwort bei diesem Schritt eingegeben werden.

_Alle Versionen_

In der Datei /root/egroupware-epl-install.log stehen jetzt am Ende nach erfolgreicher Installation die Logindaten Ihrer EGroupware.

Setzen Sie für php die Zeitzone. Zunächst suchen Sie die Datei php.ini im Verzeichnis /etc.

<pre>find /etc -name php.ini
</pre>

Editieren Sie die php.ini Datei und fügen Sie die Variable _date.timezone_ in dem entsprechenden Abschnitt der timezone Definitionen hinzu. Für Central Europe z.B:

<pre>date.timezone = Europe/Berlin
</pre>

Weitere Timezone Defnitionen finden Sie unter: [http://php.net/date.timezone](http://php.net/date.timezone) und [http://de2.php.net/manual/de/timezones.php](http://de2.php.net/manual/de/timezones.php)  

Sollten Fehler während der Installation aufgetreten sein, finden Sie Hinweise in /root/egroupware-epl-install.log und unter in /var/log/ befindlichen Logdateien. Bitte wenden Sie sich dann gegebenenfalls an den Support der EGroupware GmbH, um die Fehlerursache gemeinsam zu beheben.

Je nach geplanter Benutzeranzahl Ihrer Installation ist es sinnvoll Anpassungen an Ihrer MySQL Datenbank vorzunehmen. Details dazu finden Sie im Kapitel [MySQL und PHP Anpassungen](#K11).

_Zurück zum [Inhaltsverzeichnis](#inhalt)_

<a id="K8">

#### Ubuntu

</a>

<table border="1">

<tbody>

<tr>

<td>Commandline Installer:</td>

<td>apt-get und aptitude</td>

</tr>

</tbody>

</table>

Verfügbare Versionen:

<table border="1">

<tbody>

<tr>

<td>für Ubuntu 14.04 LTS :</td>

<td>xUbuntu_14.04</td>

</tr>

<tr>

<td>für Ubuntu 15.10 :</td>

<td>xUbuntu_15.10</td>

</tr>

<tr>

<td>für Ubuntu 16.04 LTS :</td>

<td>xUbuntu_16.04</td>

</tr>

</tbody>

</table>

_Schritt 1:_

Einrichten des benötigten EGroupware EPL Repository.

Wechseln Sie in das Verzeichnis /etc/apt/sources.list.d

<pre>cd /etc/apt/sources.list.d/
</pre>

und legen Sie die Datei egroupware-epl.sources.list

<pre>vi egroupware-epl.sources.list
</pre>

mit folgendem Inhalt an:

<pre># EGroupware EPL repository
deb http://USER:PASSWORT@download.egroupware.org/repos/stylite-epl/VERSION/ ./
</pre>

Ersetzten Sie USER und PASSWORT mit Ihren Download Zugangsdaten und VERSION mit Ihrer Ubuntu Version, z.B:

<pre># EGroupware EPL repository
deb http://peter:geheim@download.egroupware.org/repos/stylite-epl/xUbuntu_16.04/ ./
</pre>

Die Datei speichern.

_Schritt 2:_

Importieren der Download PGP Keys mit folgendem Befehl (bitte USER und PASSWORT mit Ihren Download Zugangsdaten ersetzen):

<pre>wget -O - http://USER:PASSWORT@download.egroupware.org/build%40stylite.de | apt-key add -
</pre>

_Schritt 3:_

Die Repository Informationen auffrischen mit:

<pre>aptitude update
</pre>

Installation des Datenbankservers, Webservers und der EGroupware mit:

<pre>aptitude install mysql-server egroupware-epl apache2-mpm-prefork

Ab Ubuntu 15.04 bitte:

aptitude install egroupware-epl
</pre>

Während der Installation werden Sie interaktiv dazu aufgefordert die notwendigen Benutzer und Passwörter für den MySQL Server usw. einzugeben; Ist bereits der MySQL Server installiert gewesen, muss das bereits vorhandene MySQL _root_ Passwort bei diesem Schritt eingegeben werden.

_Alle Versionen_

In der Datei /root/egroupware-epl-install.log stehen jetzt am Ende nach erfolgreicher Installation die Logindaten Ihrer EGroupware.

Setzen Sie für php die Zeitzone. Zunächst suchen Sie die Datei php.ini im Verzeichnis /etc.

<pre>find /etc -name php.ini
</pre>

Editieren Sie die php.ini Datei und fügen Sie die Variable _date.timezone_ in dem entsprechenden Abschnitt der timezone Definitionen hinzu. Für Central Europe z.B:

<pre>date.timezone = Europe/Berlin
</pre>

Weitere Timezone Defnitionen finden Sie unter: [http://php.net/date.timezone](http://php.net/date.timezone) und [http://de2.php.net/manual/de/timezones.php](http://de2.php.net/manual/de/timezones.php)  

Sollten Fehler während der Installation aufgetreten sein, finden Sie Hinweise in /root/egroupware-epl-install.log und unter in /var/log/ befindlichen Logdateien. Bitte wenden Sie sich dann gegebenenfalls an den Support der EGroupware GmbH, um die Fehlerursache gemeinsam zu beheben.

Je nach geplanter Benutzeranzahl Ihrer Installation ist es sinnvoll Anpassungen an Ihrer MySQL Datenbank vorzunehmen. Details dazu finden Sie im Kapitel [MySQL und PHP Anpassungen](#K11).

_Zurück zum [Inhaltsverzeichnis](#inhalt)_

<a id="K9">

### Das Post-Install Script

</a>

Bei der bisher beschriebenen Paketinstallation über das EGroupware EPL Repository werden zum Ende hin Konfigurationen der EGroupware mittels Programm vorgenommen, die bei einer manuellen Installation mit dem EGroupware-Setup gemacht werden.

Das post_install.php Script übernimmt diese Funktionen. Es liegt in:

<pre>/usr/share/egroupware/doc/rpm-build/post_install.php
</pre>

Die im nachfolgenden aufgeführten Parameter lassen sich vor der Paketinstallation mit yum, aptitude bzw. zypper in eine Umgebungsvariable EGW_POST_INSTALL mit export setzten.

<pre>Usage: ./egroupware/doc/rpm-build/post_install.php [-h|--help] [-v|--verbose] [--distro=(suse|rh|debian)] [options, ...] 

options and their defaults: 
--php /usr/bin/php 
--source_dir /usr/share/egroupware 
--data_dir /var/lib/egroupware 
--header $data_dir/header.inc.php 
--setup-cli $source_dir/setup/setup-cli.php 
--domain default 
--config_user admin 
--config_passwd <16 char random string> 
--db_type mysql 
--db_host localhost 
--db_port 3306 
--db_name egroupware 
--db_user egroupware 
--db_pass <16 char random string> 
--db_grant_host localhost 
--db_root root 
--db_root_pw 
--backup 
--admin_user sysop 
--admin_passwd <16 char random string> 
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
--ldap_root_pw <16 char random string> 
--ldap_context ou=accounts,$base 
--ldap_search_filter (uid=%user) 
--ldap_group_context ou=groups,$base 
--mailserver 
--smtpserver localhost,25 
--postfix 
--cyrus 
--sieve 
</pre>

Beispiele für die Verwendung von EGW_POST_INSTALL:

<pre>EGW_POST_INSTALL='--db_root_pw geheim --db_root root' yum install egroupware-epl

export EGW_POST_INSTALL='--db_port 5432 --db_type=postgres --db_host=localhost'
aptitude install egroupware-epl

/usr/share/egroupware/doc/rpm-build/post_install.php --distro=rh --start_db /usr/sbin/service mysql
</pre>

_Zurück zum [Inhaltsverzeichnis](#inhalt)_

<a id="K10">

### Einbinden von Samba/CIFS Verzeichnissen in den EGroupware Dateimanager

</a>

_Voraussetzungen_

Wenn nicht schon geschehen, installieren Sie die Pakete php-ldap und php-pecl-smbcw (zusätzlich notwendige Pakete werden über die Paketabhängigkeiten mitinstalliert).

Bitte beachten Sie, dass die Paketnamen je nach Distribution und PHP Version von den angegebenen Namen abweichen können. Nutzen Sie die search/list Option Ihres Distributions-Installers, falls die Pakete unter dem gelisteten Namen nicht gefunden werden.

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

_Verzeichnisse einbinden_

Nachdem die notwendigen Pakete wie unter „Voraussetzungen“ beschrieben auf dem System installiert sind, wie folgt in einer Terminal-Sitzung vorgehen:

unter Samba 3

<pre>cd /usr/share/egroupware/

Folgender Befehl in einer Zeile zum mounten der Eigenen Dateien:

filemanager/cli.php mount --user root_admin --password <pw einsetzen> 'smb://$user:$pass@<samba-server>/$user' '/EigeneDateien'

Analog kann auch ein gemeinsames Datenverzeichnis eingebunden werden:

filemanager/cli.php mount --user root_admin --password <pw einsetzen> 'smb://$user:$pass@<samba-server>/daten' '/daten'

Anmerkung: 
der „root_admin” ist der setup admin User mit dem zwingenden Vorsatz root_

in smb://...<samba-server>/$user steht das $user für das Verzeichnis das gemounted werden soll 
(meistens das User Home Share) – das darauf folgende mit „blank” getrennte „Verzeichnis” ist 
das EGroupware Verzeichnis in das das Samba-Verzeichnis eingebunden werden soll.
</pre>

unter Samba 4

<pre>Unter Samba 4 muss die Domäne vorangestellt werden:
smb://domain\$user:$pass@host/share

z.B: 
filemanager/cli.php mount --user root_admin --password <pw einsetzen> 'smb://domain\$user:$pass@<samba-server>/$user' '/EigeneDateien'

</pre>

<pre>Der Aufruf von
filemanager/cli.php
ohne Optionen zeigt Ihnen alle verfügbaren Optionen des Befehls.
</pre>

Die mit smb://<samba_server>/<Verzeichnis> eingebundenen Verzeichnisse und das EGroupware Zielverzeichnis werden in der EGroupware Datenbank gespeichert und bei jedem Zugriff mit Benutzer und Passwort aus der EGroupware Sitzung gemounted.

_Verbindungstests bei Problemen_

Mit den oben genannten Paketinstallationen ist auch das Programm „smbclient” enthalten. Mit diesem Programm lassen sich Verbindungstests im Problemfall durchführen.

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

_Zurück zum [Inhaltsverzeichnis](#inhalt)_

<a id="K11">

### MySQL und PHP Anpassungen

</a>

Für MySQL bzw. MariaDB gibt es vorgebene Beispielkonfigurationen der my.cnf bzw. bei MariaDB server.cnf im /usr/share/ Verzeichnisbaum. Am einfachsten suchen sie im /usr/share Verzeichnis mit find nach my\*.cnf um diese zu finden.

<pre>find /usr/share -name my\*.cnf
</pre>

Kopieren Sie die für Ihre Betriebsgrösse passendste Datei in das /etc Verzeichnis als my.cnf bzw. server.cnf anstelle der im /etc Verzeichnisbaum befindlichen my.cnf bzw server.cnf. Als meist optimal empfehlen wir die my-huge.cnf.

Wenn Sie die Datenbank nicht von bereits anderen Servern in Ihrem Netzwerk ansprechen, sollten Sie aus Sicherheitsgründen das Kommentarzeichen # der Variable skip-networking entfernen. Ebenfalls sollten sie den Parameter _log_bin_ auf Kommentar setzen, oder das Binary Logging auf 5 Tage begrenzen _expire_logs_days = 5_. Nach Ihren Änderungen und Anpassungen müssen Sie den Datenbankserver neu starten (z.B. /etc/init.d/mysqld restart).

In der php.ini und der egroupware.conf im /etc Verzeichnisbaum können wie die schon angesprochene Zeitzone noch andere Parameter-Werte an Ihre Bedürfnisse angepasst werden. Folgende Parameter-Werte sind anzupassen bzw. zu erhöhen: (Im Zweifel einfach ausprobieren; bitte beachten, dass nach Änderungen an diesen Dateien der Webserver restartet bzw. reloaded werden muss, damit sie wirksam werden.)

<pre>php_value max_execution_time 90
php_value memory_limit 128M
php_value session.gc_maxlifetime 14400
php_value upload_max_filesize 64M
php_value post_max_size 65M
</pre>

Die beiden Werte, die Sie meistens anpassen dürften sind:

php_value upload_max_filesize bestimmt die hochladbare Größe von Dateien als Verknüpfung bzw. im Dateimanager.

php_value session.gc_maxlifetime bestimmt die Dauer in Sekunden nach der bei Untätigkeit die Session beendet wird.

_Zurück zum [Inhaltsverzeichnis](#inhalt)_

<a id="K12">

### SSL (https) Zugang zu Ihrer EGroupware einrichten

</a>

Greifen Sie von Extern über das Web auf Ihre EGroupware zu, sollte dies nur mit ssl also https verschlüsselt geschehen. Der Port 80 sollte unterbunden sein und Port 443 als Standard enabled werden - im Apache als auch in der Firewall.

Ist das Apache Modul mod_ssl installiert ist auch ein rudimentäres sogenanntes Root-Sever-Zertifikat in /etc/pki installiert. Dies wird von den Browsern allerdings als unsicher eingestuft. Sollte das Sie und Ihre Mitarbeiter nicht stören kann das im Browser akzeptiert werden und die verschlüsselte Verbindung wird aufgebaut. Um dies zu umgehen, kaufen Sie sich bei einem Anbieter Ihrer Wahl ein sogenanntes SSL bzw. Wildcard SSL Zertifikat Ihrer Domäne.

Dafür benötigen Sie einen Zertifikatsrequest, den Sie wie folgt erstellen können.

Angenommen Ihre Firma heißt IT-Perfect GmbH und befindet sich in Augsburg und Ihre Domäne it-perfect.de, dann erstellen Sie den Zertifikatsrequest wie folgt auf Ihrem EGroupware Server:

einfaches SSL (ihre EGroupware URL ist: https://egroupware.it-perfect.de/egroupware):

<pre>openssl req -new -newkey rsa:2048 -nodes -sha256 -out egroupware_it-perfect_de.csr \
-keyout egroupware_it-perfect_de.key \
-subj "/C=DE/ST=Bayern/L=Augsburg/O=IT-perfect GmbH/CN=egroupware.it-perfect.de"
</pre>

Wildcard SSL:

<pre>openssl req -new -newkey rsa:2048 -nodes -sha256 -out star_it-perfect_de.csr \
-keyout star_it-perfect_de.key \
-subj "/C=DE/ST=Bayern/L=Augsburg/O=IT-perfect GmbH/CN=*.it-perfect.de"
</pre>

Den Inhalt der Datei egroupware_it-perfect_de.csr bzw. star_it-perfect_de.csr kopieren Sie dann beim Kauf in das Feld für den Zertifikatsrequest.

Nachdem Ihre Identität bzw. Sie als Domäneninhaber durch den Zertifikatsverkäufer bestätigt wurde und der Kauf zustande gekommen ist, erhalten Sie eine Zertifikatsdatei und ein sogenanntes Root bzw. Intermediate-Zertifikat zugeschickt. Diese Dateien mit der Endung .crt oder auch .pem kopieren Sie in das Verzeichnis in dem auch Ihre vorher erstellten .csr und .key Dateien sind. Dann erstellen Sie mit folgendem Befehl eine sogannte .pem Datei aus .key und .crt:

<pre>cat egroupware_it-perfect_de.key egroupware_it-perfect_de.crt >> egroupware_it-perfect_de.pem
</pre>

Jetzt bleibt nur noch in der /etc/httpd/conf.d/ssl_conf Datei die entsprechenden Pfade Ihrer Dateien einzutragen und den Apache Webserver zu restarten. z.B:

<pre>SSLCertificateFile /<ihr Pfad zu den Dateien>/egroupware_it-perfect_de.pem
# hier nachfolgend das IntermediateCA Zertifikat Ihres Ausstellers 
SSLCertificateChainFile /<ihr Pfad zu den Dateien>/CA.crt
</pre>

Nun sollte in Ihrem Browser die Information des Zertifikat-Ausstellers anzeigbar und akzeptiert sein.

_Zurück zum [Inhaltsverzeichnis](#inhalt)_

<a id="K13">

### Aktualisierung Ihrer Installation

</a>

Aus Sicherheitsgründen sollten Security Patches regelmäßig eingespielt werden. Wir empfehlen ein Update einmal pro Woche durchzuführen.

Unter RedHat und CentOS:

Manuelles Update:

<pre>yum update
</pre>

Automatisches Update:

Das Paket yum-updatesd bzw. yum-cron muss installiert sein.

In /etc/yum/yum-updatesd.conf ändert man _do_update=no_ zu _do_update=yes_. Anschliessend yum-updatesd neustarten mit: service yum-updatesd restart bzw. /etc/init.d/yum-updatesd restart.

Eine Beschreibung für yum-cron finden Sie unter: [http://man7.org/linux/man-pages/man8/yum-cron.8.html](http://man7.org/linux/man-pages/man8/yum-cron.8.html)

Unter SuSE:

Manuelles Update:

<pre>zypper update
</pre>

Automatisches Update: In Yast unter dem Punkt _online update configuration_ konfigurieren.

Unter Debian und Ubuntu:

Manuelles Update:

<pre>aptitude update; aptitude safe-upgrade;
</pre>

Automatisches Update: Per Cron Script oder cron-apt; siehe auch: [http://wiki.ubuntuusers.de/Aktualisierungen/Konfiguration?redirect=no](http://wiki.ubuntuusers.de/Aktualisierungen/Konfiguration?redirect=no) oder [http://wiki.ubuntuusers.de/cron-apt](http://wiki.ubuntuusers.de/cron-apt)

_Zurück zum [Inhaltsverzeichnis](#inhalt)_

<a id="K14">

### Lizenz aktivieren

</a>

Ab der EGroupware EPL Version 14 wurde ein Lizenzsystem eingeführt.

Mit dem Kauf Ihrer EGroupware EPL haben Sie eine Lizenz für eine bestimmte Anzahl an Benutzern erworben.

Damit Sie in Ihrer EGroupware EPL Benutzer hinzufügen können, müssen Sie Ihre Lizenz aktivieren.

Sie aktivieren Ihre Lizenz wie folgt:

*   melden Sie sich in der EGroupware mit dem Administrationsbenutzer an; bei einer Standardinstallation ist das der sysop Benutzer
*   wählen Sie das Modul Admin aus
*   im linken Feld unterhalb Admin mit Klicken auf das Pluszeichen die Liste Anwendungen öffnen
*   ein weiterer Klick auf das Plus von EPL-Funktionen zeigt Ihnen den Listenpunkt Lizenzschlüssel; diesen durch Anklicken auswählen
*   im rechten Fenster wird nun die Lizenzverwaltung angezeigt
*   in den oberen Feldern bei Benutzername und Passwort, den Benutzer und das Passwort Ihres my.egroupware.org Benutzers eintragen und speichern
*   damit ist Ihre Lizenz aktiv

* * *

_Zurück zum [Inhaltsverzeichnis](#inhalt)_

* * *

##### Ende des Dokuments

* * *