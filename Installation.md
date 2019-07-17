> [Wiki](Home) ▸ [Installation](installation) ▸ **EGroupware Installation**

Installation EGroupware 17.1
=======
This installation instruction is based on Ubuntu 16.04 (`highly recommended`), if you wish to install
EGroupware on other environments please select relevant instruction from the
below list.
<table>
	<tr>
		<td><a href="https://github.com/EGroupware/egroupware/wiki/Centos-redHat-Installation"><img src="https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/installation/distro/centos.png"/>CentOS/RedHat<img src="https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/installation/distro/redhat.png"/></a></td>
		<td><a href="https://github.com/EGroupware/egroupware/wiki/openSUSE-SLEs-Installation"><img src="https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/installation/distro/opensuse.png"/>openSUSE/SLEs<img src="https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/installation/distro/sle.png"/></a></td>
		<td><a href="https://github.com/EGroupware/egroupware/wiki/Debian-Installation"><img src="https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/installation/distro/debian.png"/>Debian</a></td>
	</tr>
</table>

> *For any Linux distribution the installation steps has to be done as user root and with root rights in a terminal session.*

* * *
## Ubuntu

> **IMPORTANT:** *EGroupware installation consists of two versions; EPL Version and Community Version. Technically, the only installation difference between EPL and Community version is their repository URLs. Please make sure you will follow relevant difference parts of your desired version.*

Are you an expert admin? then follow the Express Instruction below, otherwise
please follow [step-by-step](#step-by-step-installation) installation.

| Express Instruction
|---------------------------------
| [1](#step-1)- ``` vi /etc/apt/source.list.d/egroupware-epl.sources.list``` <br></br>Add the following lines:<br></br>```#EGroupware EPL repository```<br></br>```deb https://USERNAME:PASSWORD@download.egroupware.org/repos/stylite-epl/xUbuntu_16.04/ ./```
| [2](#step-2)- ```apt update```<br></br> See [step 2](#step-2) to add repository key
| [3](#step-3)- ```apt install egroupware-epl```<br></br>follow the installation instruction
| [4](#step-4)- ```less /root/egroupware-epl.log```
| [5](#step-5)- ***Congratulations!!!*** You may login to your EGroupware instance

******

### STEP-BY-STEP INSTALLATION

Whether you're on Ubuntu or Debian you can quickly install EGroupware by following below steps:

#### step 1:
Add EGroupware repository into source lists in order to fetch EGroupware's packages.

```
 vi /etc/apt/source.list.d/egroupware-epl.sources.list
```

For EPL Version:
```
#EGroupware EPL repository
deb https://USERNAME:PASSWORD@download.egroupware.org/repos/stylite-epl/DISTRO_NAME/ ./
```
Example:
```
#EGroupware EPL repository
deb https://peter:secret@download.egroupware.org/repos/stylite-epl/xUbuntu_16.04/ ./
```
OR

For Community Version:
```
#EGroupware Community repository
deb https://download.opensuse.org/repositories/server:/eGroupWare/DISTRO_NAME/ ./
```
Example:
```
#EGroupware Community repository
deb  https://download.opensuse.org/repositories/server:/eGroupWare/xUbuntu_16.04/ ./
```
Replace the following variables used in above urls with your own values:</br>
*USERNAME*:*PASSWORD* are your given credentials for EPL version.</br>

*DISTRO_NAME*: Means the version of distribution you're install EGroupware on it. You can find out the right version name from following list:</br>

<table>
	<tr ><td colspan="all">DISTRO_NAME</td></tr>
	<tr>
		<td>xUbuntu_17.10</td>
		<td>xUbuntu_16.04</td>
		<td>xUbuntu_14.04</td>
		<td>xUbuntu_12.04</td>
		<td>xUbuntu_10.04</td>
	</tr>
</table>


*** if you are not sure what distribution you're running, simply execute the following command:</br>
```
cat /etc/os-release
```

#### Step 2:
After adding EGroupware's repository into sources list, we need to update to fetch packages. Before doing the update we are going to make sure that we have the repository key
added.

EGroupware EPL Version:
```
wget -O - https://USER:PASSWORD@download.egroupware.org/build%40egroupware.org | apt-key add -
```
OR

EGroupware Community Version:
```
wget -nv https://download.opensuse.org/repositories/server:eGroupWare/xUbuntu_16.04/Release.key -O Release.key | apt-key add -
```
if you're not running xUbuntu_16 please see [DISTRO_NAME](https://software.opensuse.org/download.html?project=server%3AeGroupWare&package=egroupware-epl) to find out your distro specific url.

```
apt update
```

#### Step 3:

Now it's time to install egroupware-epl packages. Depends on the webserver you
would like to use with EGroupware, you may install a webserver among the egroupware-epl
packages, by default Apache will be installed.

``` apt install egroupware-epl ```

e.g. for nginx installation:

``` apt install nginx php-fpm egroupware-epl```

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

#### Step 5:
Congratulations!!!

_back to [Top](#installation)_

* * *

##### End of Document

* * *
