Menus from the AndwebIgniter platform can be managed from the CMS module and integrated in themes as widgets.
The entire menu structure of the website is organized as a tree and each menu submenu can be integrated independently and with dedicated layout and styling.

Example:

`<?php echo Modules::run('site/menus/menu', array("id"=>1)); ?>`
## Menus management module

All the menus from the public end of the website can be controlled from the Menu Manager module.

![Menus CMS](http://appsweb.ro/github_wiki/menu_interface.png)

First level menu items should be configured as menu groups in most cases.
For instance, let's assume that a landing page or a micro-website needs a top menu and footer menu.

In this case, two base menu items should be defined: TOP MENU, FOOTER MENU and should not be used to be displayed on website but rather to separate each 
 menu items.

In the probably rare case, if a website contains and will contain only one menu group, the menu items can be defined as first level items.

**They automatically belong to a root menu with the id 1.**

TOP MENU (or whatever other name that is self explanatory about it's position) will contain as a subtree all the menus that will be actually displayed on the top menu.

The same goes for the footer menu.

Each first level menu has a shortcut to copy the integration widget. The same copy to clipboard is contained in the edit menu dialog.

![Menus CMS Select](http://appsweb.ro/github_wiki/menu_interface_select.png)


## Menu integrations
### 1. How to integrate a simple menu

### 2. How to integrate a mega menu (multiple level tree of menus)
### 3. How can specify a layout for a menu
### 4. How can be defined a custom layout for menus
### 5. How can a menu be integrated in a text block

