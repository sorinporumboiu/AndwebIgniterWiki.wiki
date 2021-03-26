## General observations
Particular Javascript and CSS files should be included only the pages where needed instead of having all the declarations in a global css or javascript file.

Every Codeigniter module with a particular set of styling or Javascript functionality can use a set of functions to let the current theme know to load the extra files and the theme should have the widgets in charge with loading of these dependencies.

No more:

`<?php if ($page=="contact"){ ?>`

`<script type="text/javascript" src="/assets/sample/js/contact.js"></script>`

`<?php } ?>`

Instead, a more flexible way. Just add this in the Contact controller:
`add_js('/assets/_sample/js/contact.js');`

A theme that has the widgets that load these assets in the header called from the controller will avoid messy headers with lots of "if-s" and "else-s" with hardcoded decisions made by either a variable called "page" or some flag "is_page" or "menu_inverted" or whatever diferentiator of the theme would rarely make sense in case of a redesign.

## Available tools
`template_helper.php `
### Loading the helper
This helper is available in application/helpers/ and can be loaded in one of the two general methods for every helper in Codeigniter:
1. **Preferably:** Edit application/config/autoload.php
Append or enter the helper name in the 'helper' list: 

`$autoload['helper'] = array('url', 'template');`

2. Load manually the helper:

`<?php $this->load->helper('template'); ?>`

### Requirements for the theme
1. The theme should have the following widget before the closing `</header>` tag:

`<?php put_headers(); ?>`

This is responsible for adding css files and javascript files called to be loaded in the header area.

Alternatively, for eventual more control, the actual code that is called by the `put_headers` function can be used:

`<?php`

`$css_arr = $ci->config->item('header_css');`

`if(isset($css_arr) && count($css_arr)>0){`

  `foreach($css_arr as $css){ ?>`

   `<link href="<php echo base_url();?><php echo $css.'?t='.time();?>" rel="stylesheet" />`

 `<?php`

  `} `

`}`

`?>`



2. The theme should have the following widget before the closing `</body>` tag:

`<?php put_footer(); ?>`

This is responsible for adding javascript files called to be loaded in the footer area.

### Functions for loading css and javascript files

`add_js($file='')`

With this function the javascript file can be added in the queue of custom javascript files to be loaded in the header.
Multiple javascript files can be used in the same controller.

Example:

`add_js('/assets/theme/js/my_javascript.js');`

`add_js_code($js_code='')`

With this function inline javascript code can be added in the header of the page.

Example:

`add_js_code('var Ew={}');`
`add_js_code('var Ew1={}');`


`add_footer_js($file='')`

With this function the javascript file can be added in the queue of custom javascript files to be loaded in the footer.
Javascript is preferably to be loaded in the footer of the page for page loading considerations.


Example:

`add_footer_js('/assets/theme/js/my_javascript.js');`

`add_css($file='')`

With this function the css file can be added in the queue of custom javascript files to be loaded in the header.
CSS files should be loaded in the header of the page.
The very required css to make the website at least readable is recommended to be added with inline style declaration in the header at the moment of this article.

Example:

`add_css('/assets/theme/css/my_style.css');`
