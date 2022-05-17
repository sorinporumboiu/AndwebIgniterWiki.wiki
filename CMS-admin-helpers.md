@version: 1.2

Several CMS interface utilities are included in `/application/helpers/admin_helper.php`

The main roles for these functions are less redundant code in every module and faster development for common elements such as butons, breadcrumbs, modals, help screens, etc.

### Panel functions
Bootstrap panels are a common method to group elements
https://www.w3schools.com/bootstrap/bootstrap_panels.asp

![Simple Bootstrap Panel](http://appsweb.ro/github_wiki/simple_panel.png)

The following functions map all the HTML going on to start and finish a Bootstrap panel element.

`admin_start_panel($title=null, $class_names="panel panel-default")`

`function admin_end_panel()`

Example:

`<?php admin_start_panel("Integrare Curieri", "panel panel-default");?>`

`<?php echo Modules::run("admin/carriers/order_carriers_plugins", array("id"=>$id));?>`

`<?php admin_end_panel(); ?>`


### The header area

The header area of a CMS module has some always needed elements: the module title from the header, a list of buttons (simple links, modals or help buttons), breadcrumbs.

![The header area](http://appsweb.ro/github_wiki/admin_header.png)

`header_title($text, $icon)`

The header title markup can be quickly and clean called just as following.
Text is the actual text from the header.
Icon must be a icon class name from the included Font Awesome library.

`<?php `
`echo header_title($this->lang->line('products_headline'), "icon_bag_alt");`
`?>`


`header_menu($text, $icon, $link)`

The menus from the header can be quickly added using header_menu function.
The variables text and icon have the same description as for header_title function.
Link would be the actual link of the menu item.

`header_menu_modal($text, $icon, $link, $modal_size="#myModal")`

In case the menu is needed to open a page in a modal, the menu item should have some modal attributes to attach a modal to it.
The variables text, icon and link have the same description as for header_menu function.
The modal_size variable is one of "#myModal" (default) or "#myLargeModal" - in case a larger modal is needed.

`header_menu_help($module_name, $module, $version)`

The header yellow help button menu should open a help screen available on a URL of this form:
"http://support.appsweb.ro/index.php/wiki/article/".$module."/".$version."?embed=true"
This button will open in an iframe the content for the specified module and version from this help screen website.

### Other common elements

`link_modal($url, $link_text, $modal_title, $modal_type="myModal", $btn_class="")`

Links that should open modals instead of new pages can be short-coded with the use of link_modal, where the url is self implied parameter and link_text is the actual hyper text (could be a html instead of plain text), modal_title is the title the modal will have and modal_type is the size of the modal (myModal - default and myLargeModal for a larger modal).


### Breadcrumbs

Breadcrumbs can be added from the controller in the global $this->breadcrumbs array as this:
$this->breadcrumbs = array(

`0 => array("name"=>"Home", "url"=>"/admin/", "icon_class"=>"icon_desktop"),`

`1 => array("name"=>$this->lang->line('breadcrumbs_catalog'), "url"=>"/admin/catalog", "icon_class"=>"icon_folder-open"),`

`2 => array("name"=>$this->lang->line('breadcrumbs_products'), "url"=>"", "icon_class"=>"icon_bag"),`

`);`

These breadcrumbs will be loaded in the CMS view in a short and standardized way by including the breadcrumbs partial view:

`<?php $this->load->view('/admin/inc/breadcrumbs');?>`

### Complete header example

      <div class="row">
         <div class="col-lg-12">
            <div class="pull-right">
            <?php 
              echo header_menu($this->lang->line('products_menu_add'), "icon_plus_alt2", "/admin/products/form/");
              echo header_menu($this->lang->line('products_menu_export'), "icon_download", "/admin/products/export/");
              echo header_menu($this->lang->line('products_menu_import'), "icon_upload", "/admin/imports/new_import");
              echo header_menu_help("Products", "products", $version);
            ?>
            </div>
            <?php $this->load->view('/admin/inc/breadcrumbs');?>
            <?php 
            echo header_title($this->lang->line('products_headline'), "icon_bag_alt");
            ?>
        </div>
      </div>

### Modal link

Shortcut link to standard button with a modal display of an ajaxed view.

`link_modal($url, $link_text, $modal_title, $modal_type="myModal", $btn_class="", $modal_js_fname_callback="")`

$url - the link to the ajaxed view
$link_text - the call to action text of the button
$modal_title - the title of the modal window
$modal_type - one of the two dimensions of modals 'myModal' and 'myLargeModal'
$btn_class - the css class of the button
$modal_js_fname_callback = the javascript function that must be called back after modal display

Soon:
- AJAX delete with confirmation button
- AJAX delete file
- AJAX change item status

