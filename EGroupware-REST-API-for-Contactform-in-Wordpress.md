# EGroupware REST-API for Contactform in Wordpress
* Full documentation of the REST-API see https://github.com/EGroupware/egroupware/tree/master/doc/REST-CalDAV-CardDAV#supported-request-methods-and-examples
* EGroupware Rest-API is based on CardDAV & CalDAV (planned, not yet implemented)

**1. Install FluentFormsPro Plugin for Wordpress** to insert Contact data from the Website via REST-API into an EGroupware adressbook: https://wpmanageninja.com/downloads/fluentform-pro-add-on/

**2. Configure FluentFormsPro Plugin** - select or configure the fields which should be used in the contact form:

![](https://github.com/EGroupware/egroupware/wiki/pics/FluentFormsPro.jpg)

**3. Configure Webhook** - adapt the url to match the adressbook, where the contacts should be stored, the used fields and the credentials for Authentication:

![](https://github.com/EGroupware/egroupware/wiki/pics/FluentConfigureWebhook.jpg)

**4. Display the Contactform in the Website**

![](https://github.com/EGroupware/egroupware/wiki/pics/FluentContactForm.jpg)