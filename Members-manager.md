The members manager module provides a CMS interface, a frontend and an API for standard membership functionalities.

# CMS Interface

The CMS interface provides a list of current members registered and the member page provides access to view/edit to core data of members and also extra addons (ex subscription, marketplace products listed, member addresses, company data, posted articles, etc).

![Members list](http://appsweb.ro/github_wiki/members_list.png)

![Members daily activity tab](http://appsweb.ro/github_wiki/members_daily.png)

![Members profile view tab](http://appsweb.ro/github_wiki/members_profile.png)

![Members password or social media connections tab](http://appsweb.ro/github_wiki/members_password_social.png)

![Edit profile tab](http://appsweb.ro/github_wiki/members_profile_edit.png)

#Front end
The front end PHP files are located in application/modules/members and work as API endpoints for website purpose.

The following controllers are available:
- Member_standard - for standard member operations
- Member_address - for member addresses operations
- Member_connect - for external connections (Facebook Login, Google Login, Apple Login, etc)

## Member_standard
### API Endpoint URL
http:website.lan/members/member_standard

### Methods:
- do_create
- do_login
- do_logout
- resend_verification_email
- do_email_verify
- resend_sms
- do_validate_sms
- do_recover_password
- do_finish_recover_password
- recover_password_finish
- do_change_password
- check_is_account
- request_delete


## Member_address
### API Endpoint URL
http:website.lan/members/member_address

### Methods:
- get_address_list
- delete_address
- new_address
- new_invoice_data
- make_address_default
- load_address
- update_address

## Member_connect
### API Endpoint URL
http:website.lan/members/member_connect

### Methods:
- login - serves for both login and signup



