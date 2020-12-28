The emails manager module is a method to allow to customize the content and/or look of various emails that are sent by the website with this tool.


An email information container consists of the following:
1. Destination type selector: client or admin
2. Email list: in case the destination type, the email will be sent to this comma separated list of emails
3. Type: a unique id of this email. The hook that send the email will identify this email template by this ID.
4. Info: a comprehensive definition of the email purpose. For internal usage.
5. Subject: the email subject content
6. Content: the HTML content of the email.

### Variables and shortcuts
The email content and subject may have variables that will be pre-filled by the hook responsible with the email sending.
Ex: 
The subject or the paragraph  from the mail content "Welcome on your website, %NAME%" 
will be replaced by "Welcome on your website, John" by the email hook, where %NAME% / "John" is the name given as parameter.
Development details about how the variables replacements happen will be described bellow.

The used shortcuts must make sense in the context of the email:
%ID% information will not exist in a reset password notification.

Some predefined variables are ready to use and may be used as the context needs it:
%ID% may represent the order id in a placed order notification or the id of the lead in a lead contact form, etc.

## CMS Interface

![Emails list](http://appsweb.ro/github_wiki/email_notifications_list.png)

### Edit content WYSIWYG editor with variable shortcuts:

![Emails list](http://appsweb.ro/github_wiki/email_edit_content.png)


## Integration

Emails are attached to events programmatically using a Mails model that allow filling for the variables and sending of a notification identified by the email type for rapid identifying in a code review.

Example for reset password email:

`$this->load->model('mails_model');`

`$this->mails_model->label("RECOVER_PWD_URL", base_url("/members/member_standard/recover_password_finish/".$reset_code));`

`$this->mails_model->sendMail($email, "user_pwd_recovery_start");`

*Notes:*

The following method is useful to set a value to a variable name called VARIABLE_NAME
The text widget %VARIABLE_NAME% will be replaced with the eventual value filled with this method.

`$this->mails_model->label("VARIABLE_NAME", $variable_value);`

The following method sends the email with the email template identified by "user_pwd_recovery_start" type.

`$this->mails_model->sendMail($email, "user_pwd_recovery_start");`
