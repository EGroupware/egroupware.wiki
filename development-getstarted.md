> [Wiki](Home) ▸ [Development](development) ▸ **Get Started**

Get Started
=====
The first step to get started with EGroupware is to checkout the sources and installation on your development environment.

Assuming you have already prepared minimum requirements on your environments to run EGroupware:
* PHP 7.2+ installation with your Webserver
* any recent MariaDB/MySQL versions or PostgreSQL

You may follow below steps:

1. Go to your docroot. e.g.```cd /var/www/```

2. Clone EGroupware sources from github<br>```git clone  https://github.com/EGroupware/egroupware.git```
> if you have `ssh` access use `git clone git@github.com:EGroupware/egroupware.git` instead.

3. Go to egroupware folder. e.g.```cd egroupware```

4. Install composer.phar if you don't have it installed. https://getcomposer.org/download/

5. Run install-cli.php to install or update your EGroupware checkout 
```./install-cli.php```

6. Continue installation at  http://localhost/egroupware/setup/

7. Congratulations!!! Now you may login to your EGroupware instance by visiting http://localhost/egroupware/.
