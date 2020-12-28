The Payment Providers Manager is a module with the following roles:

1. Manager of the payment methods of a website
2. Integration gateway for payment methods plugins


#### 1. Manager of the payment methods of a website

Payment methods of website can be organized as list defining a payment method name, logo, ordering in the list, active or inactive state, description.

#### 2. Integration gateway for payment methods plugins

Some payment methods are online payment procedures that imply integration with an API from the payment method provider.
A payment plugin library must be attached to this type of payment method.
With the use of a payment plugin, particular events may be overridden: after order submit (a redirect to the payment provider portal must be performed), on return after payment from the payment provider portal, on payment status update notification, etc.


### CMS Interface

![Payment methods list](http://appsweb.ro/github_wiki/payment_providers.png)

![Payment method details](http://appsweb.ro/github_wiki/payment_providers_details.png)

