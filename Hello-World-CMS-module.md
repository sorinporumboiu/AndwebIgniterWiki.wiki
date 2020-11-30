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


`defined('BASEPATH') OR exit('No direct script access allowed');`

`require_once FCPATH."/application/libraries/fframework/admin/admin_controller.php";`

`class Helloworld extends S_Admin_Controller {`

`public $mod_version = "1.0";`

The default page of the module will be loaded by the "index" named method of the class. 
It will display the header of the module, a search module and the list of items.
Adding new elements or editing existing ones will use a modal dialog since there is little information to edit and no need to open and load an entire page with header, menus, footer, etc all over again.

![Hello World Index Method](http://appsweb.ro/github_wiki/hello_world_index_method.png)
The index method needs the language file to be loaded, sets up the breadcrumbs list, performs a search array fill from the session (if any searched data is found).
Passes the data array that may or not contain anything in the search variable and there it goes. It loads the helloworld view.

![Hello World List Hellos Method](http://appsweb.ro/github_wiki/hello_world_list_hellos.png)
That would be the list of hello-s method.
This will be integrated by an AJAX call and will display the table of elements that match the search and page criteria.
The method name should be prefixed by "list_" and followed by the name of the entity managed by the module.
In this case "hellos" and there we have it: "list_*hello*".
The method might expect the page number parameter so a ($page=0) declaration is required.

We need here the pagination library, the module language file for the view.
The pagination needs the base url of the listing page ('/admin/helloworld/list_hellos/') and the total count of all the elements that meet the search criteria.
We pass the list and the pagination object to the view:

`$data['list'] = $this->helloworld_model->get_list(20, $page);`

`$data["pagination"] = $this->pagination->create_links();`

And now we let go the list view to display the elements:

`$this->load->view('helloworld_list', $data);   `




Download the full Hello World CMS module from [Download module](http://appsweb.ro/github_wiki/hello_world_cms.zip) 