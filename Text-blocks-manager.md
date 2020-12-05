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
Examples:
Another text block can be contained in a text block.
A phone number block can be defined as plain text for its value.
But can be included in multiple text blocks in wherever places it needs to be located.
If properly designed, the user may need to change the phone number only once no matter how many places it will be displayed in the website.

Syntax:
{text_block}footer_bottom_links_col1{text_block_end}

