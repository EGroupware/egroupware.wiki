# Wordpress authentication against EGroupware OpenID Connect server

1. Add an OpenID client and credentials in EGroupware: Admin > Applications > OpenID / OAuth2 Server > Clients > Add

![](https://github.com/EGroupware/egroupware/wiki/pics/wp-openid-egroupware.png)

2. Install OpenID plugin in Wordpress

![](https://github.com/EGroupware/egroupware/wiki/pics/wp-openid-plugin-install.png)

3. Configure OpenID plugin in Wordpress

![](https://github.com/EGroupware/egroupware/wiki/pics/wp-openid-plugin-config.png)
![](https://github.com/EGroupware/egroupware/wiki/pics/wp-openid-plugin-config2.png)

4. Login Wordpress with EGroupware

![](https://github.com/EGroupware/egroupware/wiki/pics/wp-openid-login.png)

> To open your Wordpress site inside EGroupware, you need to remove the ```X-Frame-Options``` header from WP and set in the ```Content-Security-Policy``` header additional ```frame-ancestors https://your.wordpress.url```.