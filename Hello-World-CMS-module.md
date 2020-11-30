Developing CRUD CMS modules can be much quicker and more standardized using built in CMS helpers and some standard CMS patterns.

A basic CMS Module is built in a HMVC structure that consist of controller, model, views.
Additionally a language file can be added to allow multi language support of the CMS module.

The CMS module controller and views need to be located in:

`/application/modules/admin/controllers/`

`/application/modules/admin/views/`

The model should be located in 

`/application/models/`


Let us start by creating the controller Helloworld.php file and place it in application/modules/admin/controllers/

The class definition must respect Codeigniter 3 HMVC naming rules.
A "defined('BASEPATH') or die" is mandatory to make sure the php file will run only through Codeigniter index.php file and not stand alone.

The admin_controller.php should be required and extended by the Helloworld class to inherit usual operations such as user log verification, ACL, etc.
require_once FCPATH."/application/libraries/fframework/admin/admin_controller.php";

Fill in the version of the package in the public variable mod_version.
    public $mod_version = "1.0";

<?php
defined('BASEPATH') OR exit('No direct script access allowed');

/**
 * Controller
 * 
 * @package Hello World manager
 * @subpackage Admin
 * @version 1.0
 * @author andweb
 **/
require_once FCPATH."/application/libraries/fframework/admin/admin_controller.php";

class Helloworld extends S_Admin_Controller {

    public $mod_version = "1.0";



Download the full Hello World CMS module from [Download module](http://appsweb.ro/github_wiki/hello_world_cms.zip) 