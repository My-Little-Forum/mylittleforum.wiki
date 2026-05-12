## I get a blank page after installing!

* Did you properly set the write permission of the directory templates_c (see installation)?

## No e-mails are sent by the forum!

* The forum uses either the `mail()` function to send e-mails or the library [PHPMailer](https://github.com/PHPMailer/PHPMailer) with its SMTP-protocol-support.
* For using the PHP function `mail()` an e-mail sending program must be available on your server. Please ask your hosting service provider about support. For some server configurations an additional parameter is required. This parameter can be specified in Forum settings→Advanced settings→`mail_parameter`. In some shared hosting environments a commonly required parameter is `-f you@example.com` where you@example.com is an e-mail address set up in your web space account (it might also be another parameter - you may need to ask your hosting provider for this information). Known web hosting providers, where the additional parameter is required:
    * Host Europe ([FAQ](http://faq.hosteurope.de/index.php?cpid=11073))
* For using the SMTP-protocol with PHPMailer please provide the necessary login details in the file `config/php_mailer.php`. The relevant keys of `$PHP_MAILER_CONFIG` are `Host`, `Username` and `Password`. The other keys of `$PHP_MAILER_CONFIG` should normally be able to be used as they are.

## I get an error message after moving the forum to another server or after a forum software upgrade!

* In case of messages about non existing database tables or columns check if you uploaded all script files after the database upgrade. Sometimes one forgets to upload a specific script where a then outdated database query includes database table columns that doesn't exist anymore.
* If the error remains, leave a report in [project forum](https://mylittleforum.net/forum/index.php) or in [the projects issue section here on Github](https://github.com/My-Little-Forum/mylittleforum/issues).

## I get a blank or unformatted page after moving the forum to another server or after a forum software upgrade!

* Until MLF version 20251129.1: Empty the directory `templates_c` (delete the files in this directory with exception of the file `.dummy`).
* Beginning with MLF version 20260208.1: Empty the directory `infrastructure\templates_c` (delete the files in this directory with exception of the file `.dummy`).
* If the forum is reachable but unformatted, check if the forum URL in the forum settings (setting `forum_address`) reflects the actual forum address and that it ends with a slash (like `https://example.net/forum/`).

## Feature X doesn't work in browser Y!

* We test the forum with maximum three years old versions of common browsers. We use [CanIUse?](https://caniuse.com/) to support the browser tests. We don't waste our time getting it to work in completely outdated (versions, older than three years) or buggy browsers. If you have a fix for a specific browser just let us know.
