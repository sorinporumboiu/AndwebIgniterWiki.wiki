The reviews manager module serves as a review functionality for multiple type of items (users, products, etc).


# CMS Interface
The CMS Interface allows website administrators to see and moderate all the received reviews from the website.

The review objects are: reviewed user, review author, review object (not mandatory - the review can apply directly to a user or to a specific object of a owner user - ex: product, ordering, article, booking, etc) and review status (the reviews are not published by default - they must be published from the CMS interface).


![Reviews list](http://appsweb.ro/github_wiki/reviews_list.png) 

![Reviews view information](http://appsweb.ro/github_wiki/reviews_view.png) 

# Frontend integration
The frontend requires jQuery and Fancybox.

## Core files
The frontend integration requires the following core files:

HMVC Module:

/application/modules/site/controllers/Reviews.php
/application/modules/site/models/Reviews_model.php
/application/modules/site/views/review_form.php

Helper files:

/application/helpers/reviews_general_helper.php
/application/helpers/reviews_ordering_helper.php

And custom entity helpers, ex:
/application/helpers/reviews_ordering_helper.php

Javascript files:
/assets/site/review.js (jQuery compatible)

## Integration
In able to add a review button / state for an order to evaluate the ordering experience the helper reviews_general helper must be loaded and the following function must be called in the view where needed.

The display has two scenarios:

- if not reviewed a button that allows the user to open a popup for review
- if reviewed already the given rate is displayed

add_review_button("ordering", $order_data->id, " lui ".$vendor_name); 

The add_review_button parameters are:

owner - the reviewed object type, in this case "ordering" - the helper with the following name rule must exist (review_objectname_helper.php)
owner_id - the database id of the specific owner 
title -the title of the popup

## Adding other objects to be reviewed
In able to add a new object that can be reviewed a helper with the following name rule must be created:

review_objectname_helper.php

Where objectname is the chosen name of the reviewed object.
Ex: if we want to review blog articles, we could chose "blog_article" as object name and the following helper file must be created:

review_blog_article_helper.php

This helper must have a function with the name rule: reviews_objectname_get_user that will return the actual reviewed value from it's database table.

In this case the helper function will be named:

reviews_blog_article_get_user


