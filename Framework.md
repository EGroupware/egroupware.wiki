# Introduction
The EGroupware client-side framework provides a base in the browser for us to build applications on.  Comprised of several parts, it provides a consistent user experience across applications, and reduces code repetition across applications.  

## jsapi

The jsapi provides many JavaScript utilities for interacting with EGroupware.  Site configuration, cached data, user preferences, JSON, link system, utilities and more are accessed through the global, window, or application `egw` object.

## EgwApp

A common base class for application JavaScript, each app should extend as needed.  By inheriting from the base `EgwApp`, an application can easily participate in EGroupware features.  Push updates, favourites, document merge and entry sharing all have default client-side implementations and overwriting as needed can customise the behaviour.

[JavaScript in EGroupware apps](https://github.com/EGroupware/egroupware/wiki/JavaScript-in-EGroupware-apps)

## Etemplate

Our client-side rendering system, it is not part of the "framework".  It uses `.xet` XML files to build the UI out of widgets.

[Etemplate Docs](https://etemplate.egroupware.org/)

## KDots

We use kdots to manage how applications are presented to users and to manage features provided by EGroupware as a whole, and to each application by EGroupware.  It's two main pieces are webComponents: [`egw-framework`](#egroupware-framework) which wraps the whole page, and an [`egw-app`](#application-framework) for each application


# EGroupware Framework
<img width="1013" height="57" alt="Screenshot from 2025-09-17 14-24-22" src="https://github.com/user-attachments/assets/ff10df6d-0bc0-431d-9e59-f6f73133cd2a" />


`egw-framework` wraps everything and provides the header bar. 

From left to right
1. Site logo
1. App chooser
1. Open applications
1. Work timer
1. Dark mode
1. Add entry
1. Notifications
1. User menu (preferences, access, password, logout)

Applications provide their information, but the framework controls all of this.

The framework also provides optional banner and footer slots where an administrator can add site-wide content by editing `head.tpl`:
```
<egw-framework ...>
	...
	<et2-hbox slot="banner" style=" width: 100%; background-color: var(--sl-color-warning-300);	padding: 0.5em;">
		Framework banner
		<span align="center">System maintenance tonight 20:00 - 23:00</span>
	</et2-hbox>
</egw-framework>
```

<img width="1011" height="391" alt="Screenshot from 2025-09-17 15-02-21" src="https://github.com/user-attachments/assets/6fa0a522-cfde-4db5-8524-c480fe56cde6" />

# Application Framework

`egw-app` wraps the application and provides the app-header, sidebox, filter drawer etc.

## Layout
## Styling
## Features
## Slots