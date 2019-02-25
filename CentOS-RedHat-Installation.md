> [Wiki](Home) ▸ [Installation](installation) ▸ **EGroupware CentOS/RedHat Installation**

CentOS/RedHat Installation
=======
This installation instruction is based on CentOS 7. If you wish to install
EGroupware on other environments please select relevant instruction from the
below list.

<table>
	<tr>
		<td><a href="https://github.com/EGroupware/egroupware/wiki/Debian-Installation"><img src="https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/installation/distro/debian.png"/>Debian</a></td>
		<td><a href="https://github.com/EGroupware/egroupware/wiki/openSUSE-SLEs-Installation"><img src="https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/installation/distro/opensuse.png"/>openSUSE/SLEs<img src="https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/installation/distro/sle.png"/></a></td>
		<td><a href="https://github.com/EGroupware/egroupware/wiki/Installation"><img src="https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/installation/distro/ubuntu.png"/>Ubuntu</a></td>
	</tr>
</table>

> *For any Linux distribution the installation steps has to be done as user root and with root rights in a terminal session.*

* * *

> **IMPORTANT:** *EGroupware installation consists of two versions; EPL Version and Community Version. Technically, the only installation difference between EPL and Community version is their repository URLs. Please make sure you will follow relevant difference parts of your desired version.*

Are you an expert admin? then follow the Express Instruction below, otherwise
please follow [step-by-step](#step-by-step-installation) installation.

| Express Instruction
|---------------------------------
| [1](#step-1)- ``` vi /etc/yum.repos.d/egroupware-epl.repo``` <br></br>Add the following lines:<br></br>```#EGroupware EPL repository```<br></br>```[egroupware-epl]```<br>```name=EGroupware EPL (RHEL_7 VERSION)```<br>```type=rpm-md```<br>```baseurl= https://USERNAME:PASSWORD@download.egroupware.org/repos/stylite-epl/RHEL_7/ ./```<br>```gpgkey= https://USERNAME:PASSWORD@download.egroupware.org/repos/stylite-epl/RHEL_7/repodata/repomd.xml.key```<br>```gpgcheck=1```<br>```enabled=1```<br>```autorefresh=1```
| [2](#step-2)- Install PHP 7
| [3](#step-3)-<br> ```yum install mariadb-server```<br>```systemctl start mariadb```<br>```yum install egroupware-epl```<br></br>follow the installation instruction
| [4](#step-4)- ```less /root/egroupware-epl.log```
| [5](#step-5)- ***Congratulations!!!*** You may login to your EGroupware instance

******

### STEP-BY-STEP INSTALLATION

You can quickly install EGroupware by following below steps:

#### step 1:
Add EGroupware repository into source lists in order to fetch EGroupware's packages.

```
 vi /etc/yum.repos.d/egroupware-epl.repo
```

For EPL Version:
```
#EGroupware EPL repository
deb https://USERNAME:PASSWORD@download.egroupware.org/repos/stylite-epl/DISTRO_NAME/ ./
```
Example:
```
#EGroupware EPL repository
deb https://peter:secret@download.egroupware.org/repos/stylite-epl/RHEL_7/ ./
```
OR

For Community Version:
```
cd /etc/yum.repos.d/
wget https://download.opensuse.org/repositories/server:eGroupWare/DISTRO_NAME/server:eGroupWare.repo
```
Example:
```
cd /etc/yum.repos.d
wget https://download.opensuse.org/repositories/server:eGroupWare/CentOS_7/server:eGroupWare.repo
```
Replace the following variables used in above urls with your own values:</br>
*USERNAME*:*PASSWORD* are your given credentials for EPL version.</br>

*DISTRO_NAME*: Means the version of distribution you're install EGroupware on it. You can find out the right version name from following list:</br>

<table>
	<tr ><td colspan="all">DISTRO_NAME</td></tr>
	<tr>
		<td>CentOS_7</td>
		<td>CentOS_6</td>
		<td>CentOS_5</td>
	</tr>
	<tr>
		<td>RHEL_7</td>
		<td>RHEL_6</td>
		<td>RHEL_5</td>
	</tr>
</table>


*** if you are not sure what distribution you're running, simply execute the following command:</br>
```
cat /etc/os-release
```

#### Step 2:


#### Step 3:

Now it's time to install egroupware-epl packages. Depends on the webserver you
would like to use with EGroupware, you may install a webserver among the egroupware-epl
packages, by default Apache will be installed.

```
yum install mariadb-server
systemctl start mariadb
yum install egroupware-epl

```

e.g. for nginx installation:

```
yum install mariadb-server
systemctl start mariadb
yum install epel-release
yum install nginx
yum systemctl start nginx
yum install egroupware-epl
```

follow the installation instruction as shown in following figures:

> *In the following instructions whenever you leave a password field empty,
a randomized password gets generated which you can get access to it via egroupware-epl.log
file after installation is completed.*

<table>
	<tr>
			<td><img src="https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/installation/figure1.png"/></td>
			<td><img src="https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/installation/figure2.png"/></td>
	</tr>
	<tr>
		<td><img src="https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/installation/figure3.png"/></td>
		<td><img src="https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/installation/figure4.png"/></td>
	</tr>
	<tr>
		<td><img src="https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/installation/figure5.png"/></td>
		<td><img src="https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/installation/figure6.png"/></td>
	</tr>
</table>

#### Step 4:
You may check egroupware-epl.log file in order to check if everything went well during the installation plus you can get access to your egroupware credentials.

```
less /root/egroupware-epl.log
```

from this moment on you may get logged in to your EGroupware instance via the mentioned
url in egroupware-epl.log. Although, before doing that we highly do recommend to take couple of more steps to adjust couple of settings for [PHP and MyQL](https://github.com/EGroupware/egroupware/wiki/Basic-PHP-and-MySQL-Adjustments) in order to get the best performance.

**Firewall and SELinux:**
<br>CentOS-7 has its firewall by default on and it might restrict you to reaching your webserver. It's recommended to configure your firewall properly to allow access or in case you need to switch it off you may run `sudo systemctl disable firewalld`. <br/> Another restriction access might be from SELinux which is switched on by default and you need to see it properly for your environment or in case you need to set it off you may run `setenforce 1`.

> **IMPORTANT:** *Switching off above mentioned security features could cause major security risks, please configure them properly.*
>
>
#### Step 5:
Congratulations!!!

_back to [Top](#opensusesles-installation)

* * *

##### End of Document

* * *
