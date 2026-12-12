
![](https://raw.githubusercontent.com/EGroupware/egroupware/master/api/templates/default/images/logo.svg)



### [Home]()
* [What is EGroupware?](https://github.com/EGroupware/egroupware/wiki/What-is-EGroupware%3F)
* [Features](https://github.com/EGroupware/egroupware/wiki/Features)
* [History](https://github.com/EGroupware/egroupware/wiki/History)
* [License](https://github.com/EGroupware/egroupware/wiki/License)
* [Security](https://github.com/EGroupware/egroupware/wiki/Security)

### [Installation & Update](https://github.com/EGroupware/egroupware/wiki/Installation-using-egroupware-docker-RPM-DEB-package)
The installation is based on **Docker**, even for the DEB or RPM packages. The only requirement for the host system is Docker.
Since 20.1 EGroupware uses an additional push-server container and runs - for new installations - MariaDB 11.8 in a container too.

> There is no difference in most parts of the installation between **community edition** (CE) and EGroupware GmbH **EPL** subscription version. Same is true for an in-place upgrade from 17.1 and a new installation.

* [General information](https://github.com/EGroupware/egroupware/wiki/Installation-using-egroupware-docker-RPM-DEB-package)
* [Distribution specific instructions](https://github.com/EGroupware/egroupware/wiki/Distribution-specific-instructions)
* [Release Notes 23.1](https://help.egroupware.org/t/egroupware-23-1-release-notes/77411), [21.1](https://help.egroupware.org/t/egroupware-21-1-release-notes/75921)
* [New features, preferences or other important things (since release) of EGroupware 21.1](https://help.egroupware.org/t/new-features-preferences-or-other-important-things-since-release-of-egroupware-21-1/75915)
* [[Update recommendations and troubleshooting]]
* [[Tuning EGroupware for higher number of users]] (more then 100-200 concurrent!)
* [[Docker-compose installation]]: Linux, Windows, Mac, Synology, QNAP
* [Configure IMAP server to notify EGroupware about newly arriving mails](https://github.com/EGroupware/egroupware/wiki/IMAP-Push-Notifications)
* [[Running own apps in standard Docker installation]] or the old deprecated ones (Wiki, KnowledgeBase, ...)

### [Customizing EGroupware](https://github.com/EGroupware/egroupware/wiki/EGroupware-Customizing)
* [Customize EGroupware 26](https://github.com/EGroupware/egroupware/wiki/EGroupware-Customizing#Customize-EGroupware26)
* [Customize login page, logo, fonts, login box ...](https://github.com/EGroupware/egroupware/wiki/EGroupware-Customizing#Customize-general)
* [Custom translations](https://github.com/EGroupware/egroupware/wiki/EGroupware-Customizing#Custom-translations)
* [Custom fields](https://github.com/EGroupware/egroupware/wiki/EGroupware-Customizing#Custom-fields)
* [Custom etemplate](https://github.com/EGroupware/egroupware/wiki/EGroupware-Customizing#Custom-eTemplates)

### EGroupware Mail servers: new Stalwart or Dovecot/Postfix
* [EGroupware Mail v2](https://github.com/EGroupware/egroupware/wiki/EGroupware-Mail-v2) new Stalwart based (highly recommended!)
* [EGroupware Mail](https://github.com/EGroupware/egroupware/wiki/EGroupwareMail)  Dovecot/Postfix based
* [[IMAP Push Notifications]] for Dovecot 2.2+
* [[Using EGroupware Mail server with ActiveDirectory]]

### [CTI / Computer Telephone Integration](https://github.com/EGroupware/egroupware/wiki/CTI---Computer-Telephone-Integration)

### [OpenID Connect / OAuth2](https://github.com/EGroupware/egroupware/wiki/OpenID-Connect----OAuth2)

### [[Collabora Integration]]
* [Installation](https://github.com/EGroupware/egroupware/wiki/Collabora-Integration#installation)
* [Troubleshooting](https://github.com/EGroupware/egroupware/wiki/Collabora-Integration#troubleshooting)

### [Guacamole integration](https://github.com/EGroupware/egroupware/wiki/Apache-Guacamole-managed-by-EGroupware)

### [Rocketchat Integration](https://github.com/EGroupware/egroupware/wiki/Rocket.Chat-Integration)

### [Using SmallPART with a LMS](https://github.com/EGroupware/egroupware/wiki/SmallPART) (Moodle, OpenOLAT, ...)

### [Development]()
* [[JavaScript in EGroupware apps]]
* [EGroupware development environment as Docker container](https://github.com/EGroupware/egroupware/tree/master/doc/docker/development)
* [Example app repo](https://github.com/EGroupware/example)
* [How to port an app to et2](https://github.com/EGroupware/egroupware/wiki/How-to-port-an-app-to-et2)
* [Code testing](https://github.com/EGroupware/egroupware/wiki/Code-testing)
* [Translation](https://github.com/EGroupware/egroupware/wiki/Translation)
* [[Framework]]