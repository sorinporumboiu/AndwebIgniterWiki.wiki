@version:1.2

Menus from the AndwebIgniter platform can be managed from the CMS module and integrated in themes as widgets.
The entire menu structure of the website is organized as a tree and each menu submenu can be integrated independently and with dedicated layout and styling.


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

A menu's submenu tree can be integrated in the template either by adding a widget into the template or adding in a text block that contains the designated area.

The widget is either a PHP code of the bellow syntax. This widget is the HMVC mode to include the "/site/menu module", "menu" method with the parameters 
as an array.

Parameters:

"id" - the id of the menu group. it is this menu's subtree that will be loaded and displayed. The id 1 is allocated to the root menu of the tree.
"tpl" - the template of the menu to display the items. The default template is "menu" and it is located in "/modules/site/views/".
"level" - this parameter allows to be displayed a controlled number of levels of the tree (default it is 3)


Example:

`<?php echo Modules::run('site/menus/menu', array("id"=>1)); ?>`

### 2. How can specify a layout for a menu

The default layout of the menu it is a flat/one level display of the first level menu items of the subtree of the parameter menu.
A different layout can be requested by using the "tpl" parameter.

`<?php echo Modules::run('site/menus/menu', array("id"=>1, "tpl"=>"flat_menu")); ?>`

or, when using a custom menu layout, developed in the template view folder:

`<?php echo Modules::run('site/menus/menu', array("id"=>1, "tpl"=>"/template_name/inc/custom_menu")); ?>`

### 3. How to integrate a mega menu (multiple level tree of menus)

A menu that displays menus and each menu's submenus is using a template named: "megamenu"
`<?php echo Modules::run('site/menus/menu', array("id"=>1, "tpl"=>"megamenu")); ?>`


### 4. How can be defined a custom layout for menus

Custom layouts for menus can be created in the template as a menu layout file.

The layout must be sent as parameter.

`<?php echo Modules::run('site/menus/menu', array("id"=>1, "tpl"=>"/template_name/inc/custom_menu")); ?>`

### 5. How can a menu be integrated in a text block

A text block can contain more elements, including a specific menu.

A more detailed footer can have more elements: a logo image, a plain text and two submenus.

One possibility is to include the submenu widget in the template and wrap around.

or, for full CMS control, the entire html can be declared as a text block that wraps the submenu and the other static text/images.

The syntax of the menu widget is the following:

`{menu}menu_id{menu_end}`

Where "menu_id" is the id of the included menu. Soon: a layout parameter for the menu.