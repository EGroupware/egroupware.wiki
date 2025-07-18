# Collabora Integration

> EGroupware allows to edit office files online via Collabora Online Office directly within EGroupware Filemanager app.

## Installation
In a default package installation just add the ```egroupware-collabora-key``` package to your system.
It installs Collabora Online Office in it's supported version via a Docker container. 

After the package installation you have to log into EGroupware and go to **Administration >> Application >> Collabora >> Site configuration** and save the configuration page once, in order for it to write the correct Collabora configuration to ```/var/lib/egroupware/default/loolwsd/loolwsd.xml```. Collabora container should restart automatically which can take 1-2 minutes!

> It shows an **Unsupported, the support-key is missing** watermark, unless you buy a support-key from Collabora through EGroupware GmbH: https://www.egroupware.org/collabora-office/#order

> You can also use Collaboras CODE container for development and testing purpose, by using ```collabora/code:latest``` as image name in your [/etc/egroupware-collabora-key/docker-compose.yml](https://github.com/EGroupware/build.opensuse.org/blob/master/server:eGroupWare/egroupware-collabora-key/egroupware-collabora-key/docker-compose.yml#L5). There are some restrictions in the number of concurrent users with CODE!

## Troubleshooting

#### Administration >> Application >> Collabora >> Site configuration shows "Unable to load https://your.domain"

Try loading the address https://your.domain/hosting/discovery (replacing ```your.domain``` with your actual domain name). If it loads in your browser and shows a xml file, you have a problem with EGroupware server loading the file via it's (external) address from the Collabora container. This is most like a problem of your firewall not allowing your server to access itself via it's external address aka **NAT reflection**.

There are two ways to solve this:

**1.) in Docker by telling it to use the internal IP address when accessing the external URL**

There is a commented external_host setting in both EGroupware [/etc/egroupware-docker/docker-compose.yml](https://github.com/EGroupware/build.opensuse.org/blob/b195326bc1ade2a7985ce6ca62c2236929e2413b/server:eGroupWare/egroupware-docker-19.1/egroupware-docker/docker-compose.yml#L61-L62) and Collabora [/etc/egroupware-collabora-key/docker-compose.yml](https://github.com/EGroupware/build.opensuse.org/blob/b195326bc1ade2a7985ce6ca62c2236929e2413b/server:eGroupWare/egroupware-collabora-key/egroupware-collabora-key/docker-compose.yml#L17-L18) docker-compose file:
```
    #extra_hosts:
    #- "my.host.name:ip-address"
```
modify both to:
```
    extra_hosts:
    - "<your-domain>:172.17.0.1"
```
> This writes your domain-name with the default IP of the docker0 bridge (172.17.0.1) in the /etc/hosts file of both container. Please verify that you actually use the Default IP (Docker Desktop for MacOS does not!). You can also use whatever internal IP your server uses. 

Then restart both Docker container by running
```
cd /etc/egroupware-docker
docker-compose up -d
cd /etc/egroupware-collabora-key
docker-compose up -d
```

**2.) with the correct configuration on your firewall allowing your server to access itself via it's external address** 

Out of scope of this article.

**3.) Actions to convert editable files to PDF or PNG need some extra Settings - same is valid for the checkbox to merge file as PDF** 

This function from Collabora SDK API uses a different data access than usual when opening and saving documents from filemanager. Therefore, further configuration settings are usually necessary. However, it always depends on the environment and can be different. 
**Please take care for a backup, before you change configurations!** In case you need support, get in touch with us info@egroupware.org

Find out the EGroupware Docker Network:
```
docker network inspect egroupware-docker_default | grep Subnet
=>
“Subnet”: “172.19.0.0/16”,
```
In
/var/lib/egroupware/loolwsd/loolwsd.xml
```
add under
<net desc="Network settings">

two lines:

<host desc="The IPv6 loopback (localhost) address.">172\.19\.[0-9]{1,3}\.[0-9]{1,3}</host>
<host desc="The IPv6 loopback (localhost) address.">::ffff:172\.19\.[0-9]{1,3}\.[0-9]{1,3}</host>
```

Add in
/etc/egroupware-docker/docker-egroupware.override.yml
```
under

   environment:
configure

extra_hosts:
- "sub.domain.tld:172.17.0.1"
```

Collabora Docker container needs to be restarted.

## Adding further fonts

1. create a directory on the EGroupware host `/var/www/html/fonts`
2. create sub-directories for each font-family and copy the font / the *.ttf files there e.g. `my-font`
3. create a JSON file `/var/www/html/fonts/fonts.json` like
```
{
    "kind": "fontconfiguration",
    "server": "example.egroupware.org", <-- replace with your (fully qualified) hostname
    "fonts": [
        {"uri":"https://example.egroupware.org/fonts/source-sans/TTF/SourceSans3-Black.ttf"},
        {"uri":"https://example.egroupware.org/fonts/source-sans/TTF/SourceSans3-BlackIt.ttf"},
        {"uri":"https://example.egroupware.org/fonts/source-sans/TTF/SourceSans3-Bold.ttf"},
        {"uri":"https://example.egroupware.org/fonts/source-sans/TTF/SourceSans3-BoldIt.ttf"},
        --> more font-files listed here
        {"uri":"https://example.egroupware.org/fonts/source-code-pro/TTF/SourceCodePro-SemiboldIt.ttf"}
    ]
}
```
4. check the JSON syntax, e.g. with `jq`: `jq < /var/www/html/fonts/fonts.json`
5. edit your `/var/lib/egroupware/default/loolwsd/coolwsd.xml` and add the following e.g. before the closing `</config>`:
```
    <remote_font_config>
        <url desc="URL of optional JSON file that lists fonts to be included in Online" type="string" default="">https://example.egroupware.org/fonts/fonts.json</url>
    </remote_font_config>

</config>
```
6. Collabora container should automatically restart and the new font(s) should be available

> for more information see the [Collabora Online SDK](https://sdk.collaboraonline.com/docs/installation/Configuration.html#enable-download-and-availability-of-more-fonts-by-pointing-to-a-font-configuration-file)

## Installation for NON-EGroupware (e.g. Nextcloud)

The Collabora Online installation works via a Linux package, which then starts a Docker container via 

`/etc/egroupware-collabora-key/docker-compose.yml.`

In addition, a reverse proxy is set up via Nginx (default) or Apache2.

First, you must set up our repository according to the following article in the wiki: 
https://github.com/EGroupware/egroupware/wiki/Installation-using-egroupware-docker-RPM-DEB-package#installation-or-update

Only the repository is relevant for you, **do not install the egroupware-docker package!**

Then install the package: `apt install nginx egroupware-collabora-key`

Modify /etc/nginx/sites-enabled/default by adding the following e.g. behind `location / { ... }`
```
    include /etc/nginx/app.d/egroupware*.conf
```

Enter your support key (license key) as an additional "support_key tag" at the end of `/var/lib/egroupware/default/loolwsd/coolwsd.xml`:
```
    <support_key>license_key</support_key>
```

For https support you need to change the SSL settings in `/var/lib/egroupware/default/loolwsd/coolwsd.xml`:
- enabled: false
- termination: true
```
    <ssl desc="SSL settings">
        <!-- switches from https:// + wss:// to http:// + ws:// -->
        <enable type="bool" desc="Controls whether SSL encryption between coolwsd and the network is enabled (do not disable for production deployment). If default is false, must first be compiled with SSL support to enable." default="true">false</enable>
        <!-- SSL off-load can be done in a proxy, if so disable SSL, and enable termination below in production -->
        <termination desc="Connection via proxy where coolwsd acts as working via https, but actually uses http." type="bool" default="false">true</termination>
```
If Collabora container does not restart automatic, just use: `docker restart collabora-key`

In order for Collabora to be accessible via https, ports 80 and 443 must be accessible, and the following must be executed:
```
apt install python3-certbot-nginx
certbot --nginx <domain-name>
```
You must replace <domain-name> with the desired domain name, which must of course point to your server's IP via an A record.

You can then use the curl command to check that everything is working correctly:

`curl -i https://<domain-name>/hosting/discovery`

The final step is to enter the URL https://<domain-name> in Nextcloud for Collabora and give the allowed users access to the Collabora app.