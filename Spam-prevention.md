## Available spam prevention methods

The forum provides multiple methods for spam prevention. All spam prevention methods are optional and can be combined with each other method. The Spam prevention methods can be activated for visitor content only but also for the content of registered users. Postings, that are classified as spam because of the evaluations by the Bayesian filter or the Akismet service can be stored for a dedicated time, set in hours, or be immediately deleted without being recorded to the database. In case of manual training of the Bayesian filter it is recommended to set a certain amnount of time to store the postings in question because manual training cannot be carried out with postings that not/no longer exist.

### Bayesian filter

This filter method is available since version 20220508.1 (2.5.0) of My Little Forum. It is a *local service* inside a forum installation.

This filter can be applied either to postings or to contact form messages, that should be sent by e-mail, or to both. When activated and in training mode an administrator or a moderator can classify postings as ham or spam with (or without) running an automatic training of the filter. The filter counts the use of the words of a posting. Words count either as ham, what generates a positive ranking point, or as spam, what generates a negative ranking point.

Based on the positive and negative evaluations of words in the Bayesian filter, the text of postings is evaluated and if the probability of spam exceeds a threshold value, the posting is assessed as such and measures are taken. Regardless of whether in training mode, such a posting is instantly deleted or hidden and can be manually marked as spam in the view for suspected spam cases by a member of the forum team and displayed in the normal view or confirmed as spam and deleted.

The filter can not only classify postings but also e-mails, that should be sent over the contact form feature of the forum. For this it is recommended, that the filter got an extensive training with postings before. The filter needs some time and several postings as training material to be effective. Because of the fact, that every forum has different posting content, every filter training is unique for the one forum, the filter runs on.

### Bad word list

This filter method is available since version 1 of My Little Forum. It is a *local service* inside a forum installation.

A forum administrator can enter terms in the bad word list, the use of which prevents a posting from being saved or an e-mail from being sent. In contrast to the Bayesian filter, there is no weighing up of positive and negative ratings, only a 100% negative rating.

Bad words/terms are entered in a textarea, one term per line.

### Bad IP (range) list

This filter method is available since version 1 of My Little Forum. It is a *local service* inside a forum installation.

A forum administrator can enter IPs or IP ranges analogue to the bad word list one IP (range) per line. IP ranges are noted in example as `10.10.1.*` with an asterisk as placeholder or in CIDR-notation in example as `10.10.1.32/27`. Requests from an IP, recorded in the list, or from an IP in a IP range, recorded in the list, are simply blocked.

Due to the frequent change of IPs for requests, this method is not very efficient. However, especially blocking IP ranges can at least minimise the effects of denial of service attacks. It should be noted that regular requests can also come from such areas, which are then also blocked. 

### Bad user agents list

This filter method is available since version 2.0 of My Little Forum. It is a *local service* inside a forum installation.

A forum administrator can enter a user agent string analogue to the bad word list one string per line. Requests with a user agent string, recorded in the list, are simply blocked.

Please be aware, that user agent strings are, as IPs, moving targets. Especially since Artificial Intelligence (AI) is a thing and companies are collecting the content of "the whole Internet" for training of their Large Language Models (LLM), you can find new robots with new user agent strings every day.

### E-Mail address check with Stop Forum Spam

This filter method is available since version 2.3.2 of My Little Forum. It is an *external service*.

If activated, the forum sends a request to [Stop Forum Spam](https://www.stopforumspam.com/) (SFS) with the e-mail address when and only when a visitor creates an account. to check for known addresses of spam senders. If the request to SFS returns, that the address is known as spam sender, the registration will be cancelled.

### Posting and e-mail content check with Akismet

This filter method is available (at least) since version 2.2.0 of My Little Forum. It is an *external service*.

This filter can be applied either to postings or to contact form messages, that should be sent by e-mail, or to both. If enabled, the content in question is sent to the [Akismet](https://akismet.com/) service to check for suspected spam. Such a posting is instantly deleted or hidden and can be manually marked as spam in the view for suspected spam cases by a member of the forum team and displayed in the normal view or confirmed as spam and deleted.

To use the Akismet service one needs to have an API-key [one can get from Akismet](https://akismet.com/pricing/).

### Graphical and mathematical captchas

This filter method is available since version 1 of My Little Forum. It is a *local service* inside a forum installation. Captchas are deprecated and will be removed in a future version of My Little Forum.

Captchas are not a spam prevention method in the strict sense, are no longer effective by today's standards and are only present in the software for historical reasons. There are two methods, graphical captchas, showing a few letters on a more or less noisy background and mathematical captchas, in example with the task of adding or subtracting two one- or two-digit numbers. Captchas can be enabled for postings, contact-form messages or the registration form.

Because of the weak effectiveness we advise against using these methods in productive operation.

## Removed spam prevention methods

## Bad Behavior

This filter method **was** available (at least) from version 2.0 RC5 to version 20220803.1 (2.5.4) of My Little Forum. It was a *local service* inside a forum installation.

If enabled, Bad Behavior checked the postings and the contact form content against a set of rules, similar to the bad word list and the bad user agents list. Bad Behaviour checked for partial expressions and not, as for example the bad user agents list does, for complete expressions. Because their bad terms list was really short and outdated and because the project seems to be abandoned since a few years we decided to remove this spam prevention method with version 20240729.1.

No-go terms, that should immediately stop the proccessing of a posting or contact form content can be added to the bad word list instead and the rest can be handled with the Bayesian filter and the other still available methods.
