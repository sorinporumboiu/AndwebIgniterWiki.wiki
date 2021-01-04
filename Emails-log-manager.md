This module allows view all email sending that are stored also in this log after email sending.
Mails_model from version 1.1 is integrated with the Emails log manager and every email sent by sendMail is also stored the emails log database table.

Other email sendings can be integratated in this log table by just inserting a log in the database table.

Example of code:
$this->load->model('mail_logs_model');

`$mail_record = array();`

`$mail_record["to_email"]        = $to_email;`

`$mail_record["subject"]         = $message_subject;`

`$mail_record["mail_content"]    = $message_content;`

`$mail_record["date_added"]      = date("Y-m-d H:i:s");`

`if($mail_sent){`

`   $mail_record["status"]          = 1;`

`   $mail_record["date_sent"]      = date("Y-m-d H:i:s");`

`}else{`

`   $mail_record["status"]          = 99;`

`}`

`$this->mail_logs_model->store(null, $mail_record);`



The CMS interface displays the list of the emails and a method to filter and preview the email that was sent.


![CMS Interface](http://appsweb.ro/github_wiki/email_logs_manager.png)