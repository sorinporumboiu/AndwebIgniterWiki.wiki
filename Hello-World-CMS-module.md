Developing CRUD CMS modules can be much quicker and more standardized using built in CMS helpers and some standard CMS patterns.

A basic CMS Module is built in a HMVC structure that consist of controller, model, views.
Additionally a language file can be added to allow multi language support of the CMS module.

The CMS module controller and views need to be located in:

`/application/modules/admin/controllers/`

`/application/modules/admin/views/`

The model should be located in 

`/application/models/`


## Display the items
### The controller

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

### Language file
The language file must be placed in application/language/*language-name*/helloworld_lang.php
The language file is as any other Codeigniter 3 language file: a list of items in the $lang array of language definitions.
A prefix 'helloworld_' is more than welcome for consistency and to avoid naming conflicts with general language definitions (such as "name", "ordering", "status" - these should be used from the general language package).
Example:

`$lang['helloworld_menu_add']	= 'Adaugă un hello';`

### Model
Now let's create the model.
The model file name should be named `"Helloworld_model.php"` and placed in `"/application/models/"`.
The model class should have the same name and must extend `"S_Admin_Model"` class to inherit the common functionalities of the entire modules.

`class Helloworld_model extends S_Admin_Model` 

![Hello World Model get_query](http://appsweb.ro/github_wiki/hello_world_model_get_query.png)

The get_list($limit=null, $start=null) method from the S_Admin_Model will call get_query($limit=null, $start=null) from the child model.
The get_query method purpose is to build the query for listing items.
It will be called by get_list and count_all also.

### Views
First view is the index view called "helloworld".
We need a file named "helloworld.php" placed in "application/modules/admin/views/".
This view required the general skeleton of the cms layout and personalizes the header area, a search box and includes the search container:

`<div class="well" id="list_results_box" data-target='<?php echo base_url();?>/admin/helloworld/list_hellos'></div>`

A predefined javascript behavior for the container with the "list_results_box" will load the html of the list from the location from "data-target" attribute.

A predefined bevavior for the search is also available.
The form with the id "search_form" has a on submit event attached. It will perform a POST to the form action and reload the list from the container with "list_results_box" id.
Notice the standard search form action "post_search".
This is a method from the parent controller that puts the submited search form in the session under a key named "search_*controller_name*"

`<form id="search_form" action="<?php echo base_url();?>/admin/helloworld/post_search/" method="post"> `

Now, let's move to defining the actual listing view that is loaded by "list_hellos" and the list container.
The listing view is usually named "helloworld_list.php" and placed in the same "application/modules/admin/views" as the index view.
The responsibilities of this view is to generate a table with the found elements that match the search criteria and the pagination in the footer.
It is a good practice to include a "No results" fallback in case no return.

## Add/edit the items
We have the functionality to search and display items.
Now let's allow operators to add and edit items.

### The controller
Going back to the controller file, we should have a method that displays a view with an empty form or a form prefilled with the data of an element in case some id was specified in GET.

![Hello World Form](http://appsweb.ro/github_wiki/hello_world_form.png)

This method loads the language file and the model.
Detects if an id was passed in GET.
If an id is present, the element of this id is loaded with the use of the model and passed to the view.
The $id variable works like a flag - if no id was passed we have a new record to be added.
Otherwise, there is an update for the passed $id.
And, we load the view.

![Hello World Save](http://appsweb.ro/github_wiki/hello_world_save.png)

This method receives the input from POST and requires the model to save the data.
The $data array should describe all the information that will be posted.
The $id variable works like a flag - if no id was passed we have a new record to be added.
Otherwise, there is an update for the passed $id.

### Other actions

1. Delete row:

`$this->helloworld_model->delete_row("hooks", "id", $id);`

delete_row method is a general method to allow delete of table name of certain id.

2. Change status

`$this->helloworld_model->toggle($id);`

This method from the model should toggle to column named "status" from 1 to 0 and the other way around.

Other functionalities can be added by integrating modules such as SEO module or Media Gallery module for SEO and photo gallery.


Download the full Hello World CMS module from [Download module](http://appsweb.ro/github_wiki/hello_world_cms.zip) 