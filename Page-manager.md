The Page Manager module is a light Page management with a CMS component and a front end component.

# Curent version: 1.3

# CMS Interface

todo

## Widgets
### Sub page
A page can have the content of one ore more different pages inside it if that is helpful for content management.

Syntax:

`<div class="row">`

`<div class="column-1">`

   `<page alias="about_us_page"></page>`

`</div>`

`<div class="column-2">`

   `<page alias="history_page"></page>`

`</div>`

`</div>`


### Custom module

One or more custom developed Codeigniter HMVC module can be inserted in the content of a page.

Syntax:

`<module route="site/general/story" params='{"limit":10,"offset":0}'></module>`

- route is the path of the Codeigniter module as it would be used by PHP:

`Modules::run($module_route, $module_params_array);`

- params is the list of the parameters that could be passed.
It must be encoded in a json and be wrapped in quotes.

