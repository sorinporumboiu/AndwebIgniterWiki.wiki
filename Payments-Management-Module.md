The Payments Management Module is a centralized online payments across all modules in a web application.

### Data structure of a payment element
It provides a reporting of all payments with the following information structure:

**1. Ordered entity**
The entity and entity ID the payment is for
Ex: "donations" as entity and "4" as donation id for a donations module.
Or "orderings" as entity and "14" as ordering id for an ecommerce module.
Or "subscriptions" as entity and "5" as subscription id for an subscriptions module.
Etc.

**2. Payment provider**
The payment provider plugin option and the payment provider transaction id.
Ex: "netopia" as the online payment plugin and "323231" as the transaction id returned by Netopia.
Or "paypal" as the online payment plugin and "ecad32d3434" as the transaction id returned by Paypal.

**3. Transaction details**
General info of a transactions:
Payment start date
Payment complete date
Amount in web app currency
Amount in RON currency
Currency rating at the transaction start date

**4. Request info**
Payment contact info sent to the online payment provider
- First name
- Last name
- Email
- Mobile phone: Ex: 40740460969
- Address
This info is optional and will be usually requested in the payment provider page in case omitted.
Depending on the payment provider, may be asked to be reconfirmed on the payment provider page.

**5. Response**
The payment contact info that was confirmed or filled in the online payment provider page.
- First name
- Last name
- Email
- Mobile phone
- Address
This info may be empty from the return of the payment provider.

**6. Status**
The general status of a payment is received from the online payment provider and it is structured in the following sub fields:
Order action: the status of the payment
Error code: the payment provider internal error code
Error type: the payment provider internal error category
Payment message: the payment provider internal error as text

**7. Advanced response**
Eventual more advanced info may be returned from the online payment provider.

PAN masked: A mask of the credit/debit card number. Ex. ****-****-****-1234

Payment instrument ID: An internal id for transaction

Token ID: A token useful for recurrent payments

Token expiration date: 0000-00-00 00:00:00


**8. Payment response hook**
In case a successful payment occurs a hook can be attached to this event with the purpose of triggering other particular actions, other than just logging the payment. Ex: move the ordering in the "Payed" status, generate automatically the invoice for the ordering.

The hook syntax is `helper:{helper_name}:{method}` where:
The first 'helper' keyword is the module type that handles the response. 

Currently, the hooks are searched through Codeigniter helpers. Future support for controllers or HMVC modules may be developed. 

The {helper_name} is the actual name of the helper. A helper with the name "helper_name" must be a file located in `application/helpers` with the file name "helper_name.php".

The {method} is the function that handles the custom action.

Example of a hook definition:
`helper:booking_helper:booking_requests_confirm`

A helper `booking_helper.php` is located in `application/helpers` and this helper contains the function:

`booking_requests_confirm($payment)` where the $payment variable is the payment id.


### CMS interface
![Payments list](http://appsweb.ro/github_wiki/payments.png)

![Payment details](http://appsweb.ro/github_wiki/payment.png)


### Payments integration
The payment integration consists of storing a new payment entry using the `payment_model`.

The payment start is handled by the `Site/Payments` module and it is routed by the URL 

`DOMAIN_NAME/site/payment/pay/{$payment_id}`


![Payment integration](http://appsweb.ro/github_wiki/payment_integration.png)
