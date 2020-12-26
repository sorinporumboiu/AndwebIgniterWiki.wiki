The base S_Admin_Controller **must override every controller** for the administration area except the user login controller.

The S_Admin_Controller makes sure there is an authenticated user in the session.

Besides this mandatory aspect, this base controller comes with some built-in functionality for common tasks specific for a CRUD module.

Controller is located in `/application/libraries/framework/admin/`

### Methods list

* __construct
* post_search
* get_search
* pagination_config

**__construct**

The constructor of the controller is responsible for 
- loading the admin general language file 
- access verification only for authenticated users.
- loading available administration menus and modules for current user

**post_search**
This method is used by the index view to post the searched criteria of the module's listing page.
The searched fields are stored into a session variable with the name "search_CLASS_NAME" of the child module *.

* If the admin controller Foobar extends S_Admin_Controller post_search will store in a session an array under the index "search_foobar"

**get_search**
This method returns the searched criteria of the module's listing page.

**pagination_config**
This method returns a standard, consequent display of a pagination across the entire administration area.

More details on development of a CMS module [Hello World CMS module](https://github.com/sorinporumboiu/AndwebIgniterWiki/wiki/Hello-World-CMS-module).