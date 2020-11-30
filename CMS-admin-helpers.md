Several CMS interface utilities are included in `/application/helpers/admin_helper.php`

The main roles for these functions are less redundant code in every module and faster development for common elements such as butons, breadcrumbs, modals, help screens, etc.

### Panel functions
Bootstrap panels are a common method to group elements
https://www.w3schools.com/bootstrap/bootstrap_panels.asp


The following functions map all the HTML going on to start and finish a Bootstrap panel element.

`admin_start_panel($title=null, $class_names="panel panel-default")`

`function admin_end_panel()`

Example:
`<?php admin_start_panel("Integrare Curieri", "panel panel-default");?>`

`<?php echo Modules::run("admin/carriers/order_carriers_plugins", array("id"=>$id));?>`

`<?php admin_end_panel(); ?>`
