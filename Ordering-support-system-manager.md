The Ordering Support System is a tool that handles communication for a particular order between a customer and an website operator through the website my account interface from the customer perspective and the website administration interface from the webmaster/operator perspective.

Customer can post messages for a particular order from a web interface and website operator can see the questions centralized or grouped by order and reply.
Or, the other way around, the website operator can post question for more details or for updates for an order.


### CMS Interface

Administration for the support system is handled by the `Support_messages` admin module.


The Support_messages admin module contains 3 main sections:

1. The centralized view.

In this view all support messages of all orders are displayed.

![Support Center index](http://appsweb.ro/github_wiki/support_center_index.png)

2. The ordering page view

This is an order related list of messages displayed as a tab / section in the order details view.

![Support Center Widget](http://appsweb.ro/github_wiki/support_center_widget.png)

3. Predefined support messages for quick replies

In this section a list of unlimited predefined messages can be configured.
In the reply box, one of these messages can be used to quickly fill the reply content.

![Support Center Predefined Messages](http://appsweb.ro/github_wiki/support_center_predefined_messages.png)

![Support Center Post Reply](http://appsweb.ro/github_wiki/support_center_post_reply.png)


### Order details page integration

Adding the support messages functionality to the order details page can be made by adding the following widget:

`<?php echo Modules::run("admin/support_messages/ordering", array("id"=>$id));?>`

The widget should be wrapped in a panel if the ordering page has multiple tabs with the additional information of an ordering.
In this case, using the [CMS Admin helper functions](https://github.com/sorinporumboiu/AndwebIgniterWiki/wiki/CMS-admin-helpers), the full syntax will be the following:

![Support Center Widget](http://appsweb.ro/github_wiki/support_center_widget_code.png)