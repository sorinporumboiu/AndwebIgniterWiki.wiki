The text blocks manager module allows granular blocks of texts that are present on multiple pages to be edited and translated from the CMS interface.

Ex: the phone number from the header is not a page, should be not doubled in every page of the website and should not be by any means hardcoded in the theme.
It should have a text block labeled "Header Phone Number" and it's value should be loaded in the theme using text blocks module functions.

The text block module manager is meant for particular texts or slightly more complex areas of content that may include some HTML code also.
Text blocks is also a quick way to have more dynamic sections of content editable from the CMS without having to develop a custom module for a very particular case.

**Abusive use of text blocks module is discouraged. Not every piece of content from a website should be introduced in the website through the Text Blocks manager.**

A text block can also be defined to extend default module language files.

Text blocks can be organized by tags that can be also managed in the module.

### CMS Interface
![Text block module interface](http://appsweb.ro/github_wiki/text_block_module.png)

### Adding/updating a new text block 
The "Add new text block" header link will open a modal window to add a new text block.
The name of an existing block or the edit icon attached to it will open the same type of modal window but filled with the text block values.

The information structure of a text block is:
Label - the category of the block
Name - an internal name to recognize the purpose of the block
ID - an unique id of the text block that will be used by a module function to integrate the block in the theme
Content - the actual content of the block
Editor toggle - default plain text but can be toggled to a rich format text editor which is simpler to use but less flexible for usage of HTML markup.
Embed code - the PHP code widget that will load and display the block content.


![Text block module interface](http://appsweb.ro/github_wiki/text_block_edit.png)


### Widgets
Text blocks can have multiple types of widgets besides the plain content.

#### Child Text block widget
Another text block can be contained in a text block.
A phone number block can be defined as plain text for its value.
But can be included in multiple text blocks in wherever places it needs to be located.
If properly designed, the user may need to change the phone number only once no matter how many places it will be displayed in the website.

Syntax:

`{text_block}text_block_id{text_block_end}`

Where "text_block_id" is the id of the included text block.

#### Menu widget
A menu can be included in a text block as a part.
Use case example: the footer area may have a left column with some text and a submenu in the right. Maybe the same submenu of a different menu.
It can be embedded in a text block as a widget instead of writing the menu's links over again.

Syntax:

`{menu}menu_id{menu_end}`

Where "menu_id" is the id of the included menu.
Soon: a layout parameter for the menu.

#### Considered to be implemented widgets
Some other widget ideas were added in the idea pool:
**1. A module**
Ex:
`{module}products/latest_product/{/module}`
This should return the latest added product in the layout of the theme.
Or,
`{module}currency/bnr_rates/{/module}`
This should display the latest BNR rates.
**2. Form**
This, however, depends the form builder module that is not finished.

### Integration in code
The text blocks can be integrated in the theme or directly in code by using the generated embed code.
This embed code is a PHP function call and, as every PHP line of code, must be in a section between "<?php" and "?>".

The general syntax is: 

`echo text_block(text_block_id);`

when used in a display context ( in the theme files).

Or just 
`text_block(text_block_id)`

when used in other context.
Ex: 
`$message = "Warning. Pls call ".text_block('phone_number');`


### Overriding Codeigniter language lines
Standard language management in Codeigniter is managed by language files from the /application/language/ or /application/modules/module_name/language/ folder.
Each module has it's separate language file.
If an override of a language file is needed, to avoid content loss in case of an version update, it would probably a better idea to define la text block with the language line in question.
Example: 

Let's say we want to override this default "Add to cart" value into "Add to my order":

`$lang['fe_catalog_add_to_cart'] = "Add to cart";`

For this, a text block with the id "fe_catalog_add_to_cart" can be defined with "Add to my order" in the content field.


