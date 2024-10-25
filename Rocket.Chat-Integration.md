> [Wiki](Home) ▸ **Rocket.Chat Integration**

Rocket.Chat Integration
=======
## Installation

> :warning:  Rocket.Chat uses MongoDB as its database. This database requires AVX/AVX2 CPU support.
This should be ensured *before* installation. If necessary, a suitable CPU type must be set in the virtualization.
You can test for AVX/AVX2 CPU support, for example, with:
`grep avx /proc/cpuinfo`
:warning: 

Rocket.Chat needs to be installed and configured. 

> For it's configuration it is necessary to know under which domain name EGroupware and Rocket.Chat are running. 

Therefore you should install EGroupware first, add your certificate or use eg. Certbot to get one, BEFORE you attempt to install Rocket.Chat.

> If you use a MariaDB/MySQL on the host (default for 19.1) you need to make sure that user root can connect without a password, eg. by creating a /root/.my.cnf file with the following content:
```
[client]
password = secret
```
Install with the following command:
```
apt update
HTTP_HOST=example.org apt install egroupware-rocketchat
```
Replace example.org with your full qualified domain name, and apt with yum or zypper, depending on your distribution.

That will not only install Rocket.Chat, but also configure it to authenticate via OAuth against EGroupware.

> If you missed to specify the correct domain when you installed Rocket.Chat, you can always run the installation again - ***losing your chat data of cause*** - by running the following command:
```
HTTP_HOST=egw.my-new-domain.org /etc/egroupware-rocketchat/install-rocketchat.sh
```
The following steps show the configuration process in detail.

> *After installation is finished, you may want to look into some administration details e.g. to configure non-EGroupware accounts, configure Rocket.Chat to forget user session on window close (if browser is used with different EGroupware users) or to switch video-chat (Jitsi) off for GDPR reasons.*

|Installation steps
|---------------------------------
| [(1) Admin Info](#Admin-Info)- Configuring Admin username
| [(2) Organization Info](#Organization-Info)- Configuring Organizational data
| [(3) Server Info](#Server-Info)- Setting site name, language and server type
| [(4) Register Server](#Register-Server)- Selecting type of Server

> *Following steps are only necessary, if you did not specify your domain-name with HTTP_HOST environment variable*

|Only for on-premise installations
|--------------------------------
| [(5) Create OpenID Client](#Create-OpenID-Client)- Create OpenID-Identifier and secret via Admin->OpenID
| [(6) Custom OAuth](#Add-Custom-OAuth)- Configuring Custom OAuth on Rocketchat server
| [(7) General settings](#General-Settings)- Enable send and receive for iframe integration 
| [(8) File Upload](#File-Upload)- Change Storage type to FileSystem and configure the system Path 

The **setup wizard** can be reached via the address of your Rocket.Chat. So for example:
`https://domain.tld/home/`

Or more simply click on the link icon in Admin/Applications/Rocket.Chat/Site Configuration.

#### Admin Info
You need to provide a valid EGroupware username (recommended your user) to configure the first administrator of Rocket.Chat. That administrator can add additional EGroupware users as Rocket.Chat admins.
Additionally you should insert a valid email address, which is used for the registration process of Rocket.Chat.

<img src="https://www.egroupware.org/wp-content/uploads/2019/06/Admin-Info.png"/>

#### Organization Info
Organization information is just some data which gets reported to Rocket.Chat via registration but its not used in EGroupware Rocket.Chat itself.

<img src="https://www.egroupware.org/wp-content/uploads/2019/06/Organisation-Info.png"/>

#### Server Info
Here you can configure the site name is displayed in external Rocket.Chat clients. It's quite useful when using more than one Rocket.Chat.
> *It makes sense to choose a meaningful name to identify the chat server!*

Please choose a language which is common for the majority of your users. The language can be changed later on MyAccount for each user.

<img src="https://www.egroupware.org/wp-content/uploads/2019/06/Server-Info.png"/>


#### Register Server
You need to decide, if you like to register your Rocket.Chat to get push notifications for smartphones. In that case all inserted information of the configuration gets sent to Rocket.Chat!

> *EGroupware does not provide a push-service for notifications on smartphones, but you can use Rocket.Chat cloud services. Please take GDPR into account for your decision.*

If you don't need push notifications, you can skip registration and click on keep standalone.

<img src="https://www.egroupware.org/wp-content/uploads/2019/06/Register-Server-Push.png" />

Rocket.Chat is successfully installed, you can now configure additional parameters e.g. switch video-chat off or add non-Egroupware user.

<img src="https://www.egroupware.org/wp-content/uploads/2019/06/Setup-Done.png"/>

#### Create OpenID Client

> The following steps are only necessary, if you installed Rocket.Chat without specifying the domain via HTTP_HOST environment variable!

You need to create a Client-Identifier and secret via ```Admin -> OpenID / OAuth2 server -> Clients```.

Please insert a name for your Client-Identifier e.g. EGroupware Rocket.Chat and an Identifier - recommended Rocket.Chat

This Client-Identifier needs to be inserted in the next step where you add the [custum OAuth](#Custom-OAth) server in EGroupware.

The secret should be a random string (recommended minimum 12 chars), which is used and inserted in the [custom Oauth](#Add-Custom-OAuth) server configuration together with the Client-Identifier in the next step!

The Redirect URI needs to match your servername e.g. testbox.egroupware.org in my case. Using https is recommended, but only if secure connection is correctly configured!
For Allowed grants you need to choose: Authorization Code, Refresh Token and Implicit.

<img src="https://www.egroupware.org/wp-content/uploads/2019/07/OpenID.png"/>

#### Add Custom OAuth
Please go back to Rocket.Chat into `Administration -> OAuth` and click on *Add Custom OAuth*. Give it a name eg. EGroupware.

<img src="https://www.egroupware.org/wp-content/uploads/2019/07/OAuth.png"/>

At the top of the page the *custom OAuth* server EGroupware is added and you need to insert several values. Please check all red marked rows where you need to insert your data. These listed values in the screenshot are just a few important values, but all need to be inserted correctly!

URL: http(s)://servername/egroupware/openid/endpoint.php Servername needs to be matched with your servername or IP-address.

<img src="https://www.egroupware.org/wp-content/uploads/2019/07/OAuth2.png"/>

Id needs to be the Client-Identifier you previously configured for the OpenID Client! Similar is valid for the secret.

> *If you can't remember the secret you chose previously, you may re-generate and save the secret in the EGroupware OpenID client.*

See also previous tab [Create OpenID client](#Create-OpenID-Client)

<img src="https://www.egroupware.org/wp-content/uploads/2019/07/OAuth3.png"/>

Please check also our technical documentation page on Github: https://github.com/EGroupware/openid

#### General settings
Please go back to Rocket.Chat into `Administration -> General` and click on *Iframe integration*. Both *send* and *receive* need to be *enabled* in order to get iframe integrated features within EGroupware working: e.g. login / logout to Rocket.Chat automatically as soon as the user logs in or out in EGroupware.

<img src="https://www.egroupware.org/wp-content/uploads/2019/06/general-iframe.png"/>


### Video Chat
You need to decide whether to allow video-chats and screen-sharing or not for GDPR reasons.

> *EGroupware does not provide a Jitsi-server for video-chats, therefore the Jitsi-server configured by default is a public server from the open source project Jitsi Meet. Please take GDPR into account for your decision, we have not found neither any declaration of data protection on their website nor where the servers are located.*

<img src="https://www.egroupware.org/wp-content/uploads/2019/06/Video-Konferenz.png"/>

### Add non-EGroupware User
If you would like to allow non-EGroupware users to take part in your Rocket.Chat you can enable in *Account Settings* to show the *Default Login Form*.

By default we only show: EGroupware users click here and not username and password fields for external users! EGroupware users should always use the provided click here link!

<img src="https://www.egroupware.org/wp-content/uploads/2019/06/Account-Settings.png"/>

Next step is to create the non-users manually in administration users. You need to specify username and password. depending on the settings to allow password change or not, please allow or deny that the user can change the password which is switched off by default.
> *the password change in rocket.chat will not change the user password of egroupware!*

Finally, an email will be sent containing the login details for Rocket.Chat to the configured email address during the setup.

<img src="https://www.egroupware.org/wp-content/uploads/2019/06/Create-account.png"/>

#### File Upload
Here we can enable file uploads and configuring max file size, valid media types and more. Storage type should be set to FileSystem.
<img src="https://www.egroupware.org/wp-content/uploads/2020/05/Rocketchat-Filesystem.png"/>

_back to [Top](#Rocketchat-installation)_

* * *

##### End of Document

* * *
