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

## Payment plugin handler

The payments system are using 3 parts that compose a payment process:
### 1. Payment data
The record of a payment that holds the information: payment plugin, payed entity ( ex: 'ordering'), payed id ( ex: 4), payed amount (ex: 25 Eur), etc.
The payment data is generated after an ordering is placed and can be managed from an administration interface of all payments.
More details: [Payments Module Manager](https://github.com/sorinporumboiu/AndwebIgniterWiki/wiki/Payments-Management-Module)

### 2. Payment controller
The payment controller is a module that performs operation on a payment record.
This is managed by the Codeigniter controller: `/modules/site/controllers/payment.php`

Methods:
**pay($id)** - performs the start payment operation of the payment plugin associated to the payment record of the ID given as parameter.
After a order placement, if the payment requires a payment action, a redirect to: `/site/payment/pay/%PAY_ID%` will be performed.
This method displays an intermediate payment page with a generated form that usually performs a redirect to the online payment portal with the payment details sent (amount, internal transaction id, customer details)

**return_page()** - this is the return to website URL after payment. This may not be mandatory as customers may choose to just close the page after the payment. If the user presses to return to the website or the payment provider has setup a redirect to this URL after a successful payment, this is the page that should fetch the transaction results and display an adjusted message such as "Thank you for your payment" / "Payment in pending" / "Error on your payment".
URL: `/site/payment/return_page/` 

**confirm_act()** - this is a web hook open to notifications from the payment provider portal. 
Every status update from the transaction in the payment provider database will trigger a POST to the website at this URL.
Every payment provider has each specific POST fields.
URL: `/site/payment/confirm_act/`
This URL usually echoes a message in a format and syntax that the Payment provider understands and understands that the web hook took the notification successfully. 

### 3. Payment plugin library

The payment controller loads a payment library interface.
Some methods (at this point: pay, confirm_act) loads the driver associated to the payment method and performs specific methods described in the interface but implemented in the plugin.

Structure:
*Payment library interface:* and *Payment method*
Location: 
`application/libraries/paymentmethod/PaymentMethodInterface.php`

`application/libraries/paymentmethod/PaymentMethod.php`

Loading: 
$this->load->driver("paymentMethod");

#### Payment Library methods:
*get_form*

The "get_form" method generates the form data that usually is needed to be posted to the online payment portal.
Field names, structure, hashing or encryption differs from payment provider to payment provider.

*confirm_act*

The "confirm_act" method translates the POST sent to the web hook and makes the natural decisions of a payment status update:
Marks the payment as complete, error, pending, needs confirm, etc.
These statuses are different from payment provider to payment provider.
Additional hooks can be configured in the payment record.

More details: [Payments Module Manager](https://github.com/sorinporumboiu/AndwebIgniterWiki/wiki/Payments-Management-Module)

### 4. Payment plugin drivers

Payment method plugins can be added as Codeigniter drivers that are located in:

`/application/libraries/PaymentMethod/drivers/`

A payment method plugin driver must follow the following rules:

*1. File name syntax*

`PaymentMethod_*unique_name*.php`

Where "unique_name" can be a name that describes the payment method name:
Examples of names: mobilpay, euplatesc, librabank, paypal, etc.

*2. Class name syntax*

class CI_PaymentMethod_*unique_name* extends CI_Driver  implements PaymentMethodInterface

*3. Methods*

In this driver file, the customisations of the "get_form" and "confirm_act" happens.