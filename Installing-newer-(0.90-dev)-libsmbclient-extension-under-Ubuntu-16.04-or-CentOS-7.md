[PHP extension smbclient](https://github.com/eduardok/libsmbclient-php) can be used to mount Samba/SMB shares into EGroupware's filemanager. Released version 0.8 form Ubuntu 16.04 or IUS is extrem slow, which is fixed in current development version 0.9-dev.

EPL installation instructions contain [examples how to use Samba/SMB shared in EGroupware](https://github.com/EGroupware/egroupware/wiki/EGroupware-EPL-Installation#embed-sambacifs-shares-into-egroupware-filemanager).

### Ubuntu 16.04
<pre>
    git clone https://github.com/eduardok/libsmbclient-php.git
    cd libsmbclient-php/
    apt-get install php7.0-dev libsmbclient-dev
    phpize
    ./configure
    make
    make install
    mv /etc/php/mods-available/smbclient.ini /etc/php/7.0/mods-available/
    cd /etc/php/7.0/mods-available/apache2
    ln -s /etc/php/7.0/mods-available/smbclient.ini 20-smbclient.ini
    service apache2 restart
</pre>

### RHEL/CentOS 7 with php70u from IUS repo
<pre>
    yum groupinstall 'Development Tools'
    yum install git php70u-devel samba-devel
    git clone https://github.com/eduardok/libsmbclient-php.git
    cd libsmbclient-php/
    ./configure
    make
    make install
    vi /etc/php.d/99-smbclient.ini # extension=smclient.so
    service httpd restart
</pre>