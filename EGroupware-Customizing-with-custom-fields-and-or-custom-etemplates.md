# EGroupware Customizing with custom fields and/or custom etemplates
## Customize login page, logos, fonts
**1. Upload Logs, favicon, Background image and fonts for EGroupware**
* Go to Admin -> App configuration -> tab Appearance
* Admin can upload a logo, which is used for login page and in EGroupware Header or two different ones e.g. different background color or format, in general its possible to use SVG, JPG or PNG - recommendation is SVG!
* Admin can upload one or several back ground images for the login page, they are used by chance on any reload of the page.
* Admin can also add some titles and links e.g. to your website
![Admin - App configuration - Appearance](https://www.egroupware.org/wp-content/uploads/App-configuration.png)
* **NEW**: Admin can upload 2 different fonts, called "EGroupware" and "EGroupware Bold", EGroupware is used instead of the default font in whole EGroupware. EGroupware and EGroupware Bold are also available in the Text editor (at the bottom of all fonts). 
Please be aware that a custom font used in email is not included in the sent mail and therefore the display can be different for the recipient!
![Upload max two fonts for EGroupware](https://www.egroupware.org/wp-content/uploads/App-configuration-upload-fonts.png)

**2. Adapt login box e.g. remove "remember me" or add/remove language selector**
* Go to Admin -> App configuration -> tab Security: 2-Factor Authentication and remember me token
![configure 2FA & Remember me token ](https://www.egroupware.org/wp-content/uploads/disable-remember-me.png)
* Go to Admin -> App configuration -> tab General: Show language select box on login page?
![Admin - App configuration - General](https://www.egroupware.org/wp-content/uploads/language-selector.png)

**3. Configure registration of users or lost password links using registration app**
* Go to Admin -> Applications -> Registration -> App configuration
![Admin - Applications - Registration - App configuration](https://www.egroupware.org/wp-content/uploads/registration.png)
* Admin can configure which fields should be displayed for registration of new users, messages and several other options, see screenshot above
* Admin can configure what is displayed in the login box e.g. only lost password link or also registration
* If Admin want to customize more detailed the registration form, this can be done with a custom etemplate "registration_form.xet"

**4. Change login screen message** e.g. to add infos or imprint to the login page
* Go to Admin-> Change login screen message
* There are 2 options for "login screen" and "home screen" and Admin can choose or set it per language (english is the default and will be used, if there is no specific language set)
* The text editor allows to add text, set color in html or change the font (including EGroupware fonts). Additionally Admin can specify css to e.g. position imprint or address top left/right. Or hide EGroupware icons of login box or on the bottom of the page.
![Admin - Change login screen message](https://www.egroupware.org/wp-content/uploads/login-screen-message.png)

## Custom fields

## Custom eTemplates