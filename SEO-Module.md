This module provides an option to edit meta-tags and og-tags for any item that would need this feature by just inserting a widget in the CMS edit item form page.

![SEO Module Header data](http://appsweb.ro/github_wiki/seo_module_header.png)

![SEO Module Facebook OG tags](http://appsweb.ro/github_wiki/seo_module_facebook_tags.png)

![SEO Module Preview](http://appsweb.ro/github_wiki/seo_module_preview.png)

This module can be added in the edit item form by adding this widget:

`<?php echo Modules::run("admin/seo/form", array("id"=>$id, "owner"=>"item_table_name", "alias"=>$data->alias ));?>`

Where:
id is the database id of the item
item_table_name is the database name of the table of the item
"alias" is the URL code of the item

## Front end integration

!It is recommended to use the render_seo method of the SEO library.

`// SEO Loading`

`$this->load->library('seo');`

`$seo = $this->seo_model->load("blog", $data["post"]->id);`

`$seo_fallback = new stdClass();`

`$seo_fallback->og_title = $seo_fallback->meta_title = $data["post"]->title;`

`$seo_fallback->og_description = $seo_fallback->meta_description = $data["post"]->short_descr;`

`$this->seo->render_seo($seo, $seo_fallback);`

