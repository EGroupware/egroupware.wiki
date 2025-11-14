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

`egw-app` wraps the application and provides a consistent user interface across applications

## Layout
<img width="1019" height="571" alt="Screenshot from 2025-11-14 13-49-51" src="https://github.com/user-attachments/assets/42303886-a183-4918-a558-2b45dbc64c06" />

## Styling

When styling an application, use a LESS file named `<appname>/templates/default/app.less`.
[Styling details](https://etemplate.egroupware.org/getting-started/styling/) 
```less
/* Wrap your CSS to avoid style bleed */
egw-app[name="<appname>"] {
	/* Start with application-wide styles */
	.highPriority {
		/* Use CSS variables to match the rest of the system, and handle dark mode and theming automatically */
		color: var(--warning-color)
	}

	/* Template specific customisations */
	#<appname>-index {
		...
	}
	#<appname>-edit {
	}
}
```
It is acceptable and encouraged to break up your styles into multiple files for the usual reasons of clarity and maintainability.

```less
egw-app[name="<appname>"] {
  @import "app-custom.less";
  @import "list.less";
  @import "edit.less";
}
```
## Features

The framework application object provides access to several optional features with a common interface.  These features are enabled when the application supports them.  Only Categories can be fully customised, the others use a standard interface with data provided by the application.

<img width="147" height="198" alt="Screenshot from 2025-11-14 14-53-02" src="https://github.com/user-attachments/assets/dca02a47-f1b1-432e-850a-6e3567fbd4ec" />


### Preferences
Implement the 'settings' hook and "Preferences" will show in the application menu

### ACL Rights
Implement the 'acl_rights' hook and "Access" will show in the application menu.

### Categories
Implement the 'categories' hook and "Categories" will show in the application menu.
If you return a URL instead of `true`, you can customise the categories UI.

### Favorites
Implement the 'sidebox_menu' hook, and send sidebox data with a title of 'Favorites'

```PHP
// Magic favorites menu
$GLOBALS['egw']->framework->sidebox(static::APPNAME, lang('Favorites'), Api\Framework\Favorites::list_favorites(static::APPNAME));
```
Favorites will show in the sidebox and filter drawer.

## Slots

The `egw-app` element has many slots where content can be added into different places.  To add content to a particular slot, set the  `slot` element on a _top-level_ element.

```xml
<!-- This entire template will be slotted into the egw-app, to the left above the favorites -->
<template id="calendar.sidebox" slot="left-top">
	<calendar-date id="date" aria-labelledby="overviewHeader">
		<!-- 
		This widget is a child of the <calendar-date>, and will be be ignored by the framework.
		It will be slotted into its parent element.
		-->
		<et2-image name="edit" slot="prefix"></et2-image>
	</calendar-date>
	<et2-calendar-owner id="owner"...></et2-calendar-owner>
</template>

<!-- No slot attribute, so this goes in the main content area -->
<template id="addressbook.index">
	<!-- 
	TOP LEVEL widgets inside a <template> will be found and moved in the DOM if they have the slot attribute.
	This sub-template will be slotted into the egw-app's application header.
	-->
	<template template="addressbook.index.header" slot="main-header"></template>

	<!-- No slot attribute, so this stays in its template as normal -->
	<nextmatch id="nm" template="addressbook.index.rows" span="all"/>
</template>
```

### Slot list
The main application content goes in the default slot by omitting the slot attribute. Most slots are hidden if they have no content.
1. main-header - Top of app.  Contains logo, application toolbar, search box etc.
1. header-actions - Top right - filter, refresh, print & menu live here
1. filter - Custom filter panel content, leave empty for auto-generated filters from nextmatch widget
1. header - Top of main content
1. footer - Very bottom of the main content.
1. left - Optional content to the left.  Use for application navigation.
1. left-header - Top of left side
1. left-top - Between left-header and Favourites
1. left-footer - bottom of left side
1. right - Optional content to the right.  Use for application context details.
1. right-header - Top of right side
1. right-footer - bottom of right side