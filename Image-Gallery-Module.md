The image gallery module adds a photo gallery feature to any item that would need a gallery.
A photo gallery consists of multiple images with the possibility to mark one as featured, unpublish photos, delete photos, drag and drop to add photos.
Each photo can have a title.

![Drag and drop images](http://appsweb.ro/github_wiki/image_gallery_drag_and_drop.png)

![Image gallery list](http://appsweb.ro/github_wiki/image_gallery_list.png)

The cms integration consists in adding this widget in the edit page of the item.

`<?php echo Modules::run("admin/images/form", array("id"=>$id, "owner"=>"item_id_table_name"));?>`

Where: 
$id is the id of the edited item
"item_id_table_name" is database table name of the item.
