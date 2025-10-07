## Forum settings

- Log in as admin (with the access data you specified during the installation or your own if you was later declared to be an administrator; the login link is on the top right of the forum main page).
- After logging in a link "Admin" should appear. Click on this link to access the admin area.
- Click on the link to the forum settings. A form with the most important configuration settings appears.
- After editing the settings click on the "OK - Save settings" button below.

## Advanced settings

Below the settings form there's a link to the advanced settings. Following this link you see a form with the alphabetically ordered list of **all** settings where you can change the values of all these setting variables:

<dl>

<dt>access_for_users_only</dt>
<dd>Whether only registered users have access to the forum (1) or not (0).</dd>
<dt><s>access_permission_checks</s></dt>
<dd>Whether to perform IP and user agent checks (1) or not (0); do not edit, is set automatically if you specify banned IPs or user agents (since version 2.1). This setting moved away from the settings but will be enabled or disabled automatically with listing of banned IPs or user agents in the spam prevention settings.</dd>
<dt>ajax_preview</dt>
<dd>AJAX Preview (AJAX Preview) enabled (1) or disabled (0) (since version 2.2).</dd>
<dt>akismet_check_registered</dt>
<dd>whether posts by registered users should be checked with Akismet (1=on/0=off, only if akismet_key is set).</dd>
<dt>akismet_entry_check</dt>
<dd>Check forum entries for spam with akismet (1=on/0=off, only if akismet_key is set).</dd>
<dt>akismet_key</dt>
<dd>Key for the akismet service (Wordpress API Key).</dd>
<dt>akismet_mail_check</dt>
<dd>Check email messages for spam with akismet (1=on/0=off, only if akismet_key is set).</dd>
<dt>auto_delete_spam</dt>
<dd>Number of hours after spam should be deleted automatically (only if akismet_key is set or the Bayesian filter (B8) is activated, 0=disabled).</dd>
<dt>auto_lock</dt>
<dd>Number of replies after a thread will be locked automatically (0=disabled).</dd>
<dt>auto_lock_old_threads</dt>
<dd>Number of days after a thread will be locked automatically (0=disabled).</dd>
<dt>autolink</dt>
<dd>Whether URLs should be replaced by links (1) or not (0).</dd>
<dt>autologin</dt>
<dd>Should automatic log in by cookie be available? (1=enabled/0=disabled)</dd>
<dt>avatar_max_filesize</dt>
<dd>Maximum filesize of avatar images in KB.</dd>
<dt>avatar_max_height</dt>
<dd>Maximum avatar height in px.</dd>
<dt>avatar_max_width</dt>
<dd>Maximum avatar width in px.</dd>
<dt>avatars</dt>
<dd>Avatars enabled for postings and profiles (2), only for profiles (1) or disabled (0).</dd>
<dt><s>bad_behavior</s></dt>
<dd>Bad-Behavior spam protection (1=enabled/0=disabled). <b>Gone</b> with version 20240729.1</dd>
<dt>b8_auto_training</dt>
<dd>Determines whether spam-or-ham classification by the Bayesian filter is performed automatically (1) or manually with a check by a forum team member (0).</dd>
<dt>b8_entry_check</dt>
<dd>Determines whether posts are checked with the filter.</dd>
<dt>b8_mail_check</dt>
<dd>Determines whether emails created in the contact form are checked with the filter.</dd>
<dt>b8_spam_probability_threshold</dt>
<dd>Threshold between 0% and 100% for spam detection. 80% means that, statistically speaking, 20 out of 100 entries will be classified as spam even though they are not spam. The classification can be changed retrospectively if spam posts are not deleted automatically (with setting `auto_delete_spam`).</dd>
<dt>bbcode</dt>
<dd>BB Codes (1=enabled/0=disabled)</dd>
<dt>bbcode_code</dt>
<dd>BB Code for code (1=enabled/0=disabled).</dd>
<dt>bbcode_color</dt>
<dd>BB Code for text color (1=enabled/0=disabled)</dd>
<dt><s>bbcode_flash</s></dt>
<dd>BB Code to insert flash videos (1=enabled/0=disabled; since version 2.1). <b>Gone</b> with version 20220508.1</dd>
<dt>bbcode_img</dt>
<dd>BB Code for images (1=enabled/0=disabled)</dd>
<dt>bbcode_latex</dt>
<dd>BB Code for TeX formulas (1=enabled/0=disabled). To enable it, specify the URL of a TeX image service in the setting <b>bbcode_latex_uri</b>. Introduced in version 20220508.1. Replaces the BB-code <b>bbcode_tex</b>.</dd>
<dt>bbcode_latex_uri</dt>
<dd>The URL to the MathJax library for rendering of the BB Code for TeX formulas. Introduced in version 20220508.1.</dd>
<dt>bbcode_media</dt>
<dd>BB Code for media support (1=enabled/0=disabled). Supported file types are </dd>
<dt>bbcode_size</dt>
<dd>BB Code for text size (1=enabled/0=disabled)</dd>
<dt><s>bbcode_tex</s></dt>
<dd>BB Code for TeX formulas. <b>Gone</b> with version 20220508.1. Replaced by the settings <b>bbcode_latex</b> and <b>bbcode_latex_uri</b>. <s>To enable it, specify the URL of a TeX image service (e.g. http://chart.apis.google.com/chart?cht=tx&chl=) (since version 2.2).</s></dd>
<dt>captcha_email</dt>
<dd>CAPTCHA in contact form graphical (2), mathematical (1) or disabled (0).</dd>
<dt>captcha_posting</dt>
<dd>CAPTCHA in posting form graphical (2), mathematical (1) or disabled (0).</dd>
<dt>captcha_register</dt>
<dd>CAPTCHA in register form graphical (2), mathematical (1) or disabled (0).</dd>
<dt>cookie_validity_days</dt>
<dd>Number of days cookies are valid (since version 2.1).</dd>
<dt>count_users_online</dt>
<dd>Users online count period in minutes (0=disabled).</dd>
<dt>count_views</dt>
<dd>Views counter (1=enabled/0=disabled)</dd>
<dt>daily_actions_time</dt>
<dd>Time to perform the "daily actions" (clearing up data etc.); e.g. "3:30" means that the first request after 3:30 AM (server time) will trigger it (since version 2.1).</dd>
<dt>data_privacy_agreement</dt>
<dd>whether unregistered users have to agree to the data privacy statement in order to post messages or register</dd>
<dt>data_privacy_statement_url</dt>
<dd>URL of the data privacy statement</dd>
<dt>deep_reply</dt>
<dd>From which level (number) a reply is handeled as "deep reply" (affects the indentation).</dd>
<dt>default_email_contact</dt>
<dd>Whether e-mail addresses of users are contactable (1) or not (0) by default.</dd>
<dt>default_view</dt>
<dd>default tree structure view (0) or table view (1).</dd>
<dt>delete_inactive_users</dt>
<dd>Number of days after notified inactive users account get deleted.</dd>
<dt>delete_ips</dt>
<dd>Number of hours after IP addresses should be deleted. Note that deleting IPs is done once per day ony so IPs might be saved up to 24 hours even though a smaller value was specified (0 = no deletion).</dd>
<dt>dont_reg_edit_by_admin</dt>
<dd>Unnoticed edit of entries by admins (1=enabled/0=disabled).</dd>
<dt>dont_reg_edit_by_mod</dt>
<dd>Unnoticed edit of entries by moderators (1=enabled/0=disabled).</dd>
<dt>edit_delay</dt>
<dd>Number of minutes after a posting will be marked as edited when editing (only if show_if_edited is set to 1).</dd>
<dt>edit_max_time_period</dt>
<dd>Maximum time period a posting can be edited.</dd>
<dt>edit_min_time_period</dt>
<dd>minimum time period a posting can be edited even if got replies and user_edit_if_no_replies set to 1</dd>
<dt>email_maxlength</dt>
<dd>Maximum length of email addresses</dd>
<dt>email_notification_unregistered</dt>
<dd>Whether unregistered users can receive e-mail notifications (1) or not (0).</dd>
<dt>empty_postings_possible</dt>
<dd>Whether postings without text are possible (1) or not (0).</dd>
<dt>entries_by_users_only</dt>
<dd>Whether only registered users can post messages (1) or unregistered users, too (0).</dd>
<dt><s>flash_default_height</s></dt>
<dd>default height of flash videos (only if bbcode_flash is enabled; since version 2.1). <b>Gone</b> with version 20220508.1.</dd>
<dt><s>flash_default_width</s></dt>
<dd>default width of flash videos (only if bbcode_flash is enabled; since version 2.1). <b>Gone</b> with version 20220508.1.</dd>
<dt>flood_prevention_minutes</dt>
<dd>how many minutes an IP address is blocked from posting again (0=disabled)</dd>
<dt>fold_threads</dt>
<dd>whether the threads are folded (1) or not (0) by default</dd>
<dt>forum_address</dt>
<dd>URL of the forum</dd>
<dt>forum_description</dt>
<dd>A short description of the forum.</dd>
<dt>forum_disabled_message</dt>
<dd>A message displayed if the forum is disabled.</dd>
<dt>forum_email</dt>
<dd>The forums own e-mail address, used as the sender address for e-mails.</dd>
<dt>forum_enabled</dt>
<dd>whether the forum is enabled (1) or not (0)</dd>
<dt>forum_readonly</dt>
<dd>readonly mode enabled (1) or disabled (0)</dd>
<dt>home_linkaddress</dt>
<dd>URL of the home link</dd>
<dt>home_linkname</dt>
<dd>name of the home link (empty=disabled)</dd>
<dt>hp_maxlength</dt>
<dd>maximum number of characters of a homepage address</dd>
<dt>language_file</dt>
<dd>name of the language file</dd>
<dt><s>last_changes</s></dt>
<dd>Timestamp of the last setting changes, do not edit (since version 2.2). This setting moved away from the settings.</dd>
<dt>last_reply_link</dt>
<dd>no function in current version</dd>
<dt>latest_postings</dt>
<dd>Number of latest postings should be displayed in a list on the index page (0=disabled)</dd>
<dt>link_open_target</dt>
<dd>Can be set to <code>_self</code>, <code>_parent</code>, <code>_top</code> or a valid name of a parent document to make links in postings escape from an iframe in which the forum runs in. A free chosen name <em>must</em> have a length up to 254 characters composed from latin letters and digits and <em>must</em> beginn with a latin letter.</dd>
<dt>location_maxlength</dt>
<dd>maximum number of characters in location name</dd>
<dt>location_word_maxlength</dt>
<dd>maximum length of a word in the location name</dd>
<dt>mail_parameter</dt>
<dd>sets additional_parameters for the php <code>mail()</code> function</dd>
<dt><s>max_read_items</s></dt>
<dd>Maximum number of read postings saved in user settings and cookie (since version 2.2) <b>Gone</b> with version 2.4.3, from then on see <i><b>read_state_expiration_method</b></i> and <i><b>read_state_expiration_value</b></i>.</dd>
<dt>max_email_time</dt>
<dd>Maximum time in seconds from loading the contact form until the content of a message <i>must</i> be submitted.</dd>
<dt>max_posting_time</dt>
<dd>Maximum time in seconds from loading the entry form until the content of a message <i>must</i> be submitted (loading the preview or save the entry).</dd>
<dt>max_register_time</dt>
<dd>Maximum time in seconds from loading the registration form until the userdata <i>must</i> be submitted.</dd>
<dt>min_email_time</dt>
<dd>Minimum time in seconds from loading the contact form that must elapse before the content of a message <i>is allowed</i> to be submitted (flodding prevention).</dd>
<dt>min_posting_time</dt>
<dd>Minimum time in seconds from loading the entry form that must elapse before the content of a message <i>is allowed</i> to be submitted (loading the preview or save the entry, flodding prevention).</dd>
<dt>min_pw_digits</dt>
<dd>Minimum number of digits a chosen password <i>must</i> contain.</dd>
<dt>min_pw_length</dt>
<dd>minimum number of characters in passwords</dd>
<dt>min_pw_lowercase_letters</dt>
<dd>Minimum number of lowercase letters a chosen password <i>must</i> contain.</dd>
<dt>min_pw_special_characters</dt>
<dd>Minimum number of so called special characters a chosen password <i>must</i> contain.</dd>
<dt>min_pw_uppercase_letters</dt>
<dd>Minimum number of uppercase letters a chosen password <i>must</i> contain.</dd>
<dt>min_register_time</dt>
<dd>Minimum time in seconds from loading the registration form that must elapse before the userdata <i>is allowed</i> to be submitted.</dd>
<dt>name_maxlength</dt>
<dd>maximum number of characters in user names</dd>
<dt>name_word_maxlength</dt>
<dd>maximum length of words in postings and e-mails</dd>
<dt><s>next_daily_actions</s></dt>
<dd>time when the next "daily actions" will be performed (see daily_actions_time); is set automatically, do not edit (since version 2.1). This setting moved away from the settings.</dd>
<dt>notify_inactive_users</dt>
<dd>Notify users who wasn't active for a long time per e-mail about the upcoming deletion of their accounts, which they can avoid by logging into the forum. See also <i><b>delete_inactive_users</b></i></dd>
<dt>page_browse_range</dt>
<dd>range of the page browse navigation</dd>
<dt>page_browse_show_last</dt>
<dd>whether the last page should be displayed (1) or not (0) in the page browse navigation</dd>
<dt>profile_maxlength</dt>
<dd>maximum number of characters in profiels</dd>
<dt>quote_symbol</dt>
<dd>character used as quote symbol</dd>
<dt><s>read_state_expiration_date</s></dt>
<dd>Number of days the info about an entry was read by a certain user should be stored (since version 2.4). <b>Gone</b> with version 2.4.3, from 2.4.3 on see <i><b>read_state_expiration_method</b></i> and <i><b>read_state_expiration_value</b></i>).</dd>
<dt>read_state_expiration_method</dt>
<dd>Method to use for limiting the number of stored info about which entries was read by whom (since version 2.4.3, see also <i><b>read_state_expiration_value</b></i>. Possible values:
<ul>
<li>0: the read status of an entry, read by a specific user, will remain for the life time of the forum</li>
<li>1: number of entries per user (was setting max_read_items before, default value was increased from 200 to 500!)</li>
<li>2: number of days until an entry outdates</li>
<li>3: remove entries in the moment, when a thread gets automatically locked</li>
</ul>
</dd>
<dt>read_state_expiration_value</dt>
<dd>Number of days or number of entries for which the info about it was read by a certain user should be stored (since version 2.4.3, see also <i><b>read_state_expiration_method</b></i>.</dd>
<dt>register_mode</dt>
<dd>whether users can register themselves (0), themselves with admin/mod activation (1) or can be registered only by admins (2)</dd>
<dt>remember_last_visit</dt>
<dd>set cookie with time of last visit to mark new postings (1=enabled/0=disabled)</dd>
<dt>remember_userdata</dt>
<dd>function to remember the user data by cookie (1=enabled/0=disabled)</dd>
<dt>rss_feed</dt>
<dd>RSS Feeds enabled (1) or disabled (0)</dd>
<dt>rss_feed_max_items</dt>
<dd>maximum number of items in RSS Feeds</dd>
<dt>save_spam</dt>
<dd>whether to save spam (marked as spam) (1) or not (0) if Akismet is enabled</dd>
<dt>search_results_per_page</dt>
<dd>number of search results per page</dd>
<dt>session_prefix</dt>
<dd>must be changed if there are several forum installations on the same domain</dd>
<dt>show_if_edited</dt>
<dd>Show if a posting was edited (1) or not (0).</dd>
<dt>signature_maxlength</dt>
<dd>maximum number of characters allowed in the sugnature</dd>
<dt>smilies</dt>
<dd>Smilies (1=enabled/0=disabled)</dd>
<dt>stop_forum_spam</dt>
<dd>Whether the spam protection service Stop Forum Spam should be used (1) or not (2)</dd>
<dt>subject_maxlength</dt>
<dd>maximum number of characters allowed in the subject</dd>
<dt>subject_word_maxlength</dt>
<dd>maximum number of characters of words in the subject</dd>
<dt>syntax_highlighter</dt>
<dd>syntax highlighter (1=enabled/0=disabled) (needs more info)</dd>
<dt>tag_cloud</dt>
<dd>tag cloud (1=enabled/0=disabled)</dd>
<dt>tag_cloud_day_period</dt>
<dd>number of days relevant for the tag cloud</dd>
<dt>tag_cloud_scale_max</dt>
<dd>maximum word weight for the tag cloud</dd>
<dt>tag_cloud_scale_min</dt>
<dd>minimum word weight for the tag cloud</dd>
<dt>tags</dt>
<dd>tags (1=enabled/0=disabled)</dd>
<dt>temp_block_ip_after_repeated_failed_logins</dt>
<dd>temporarily block an ip after repeated failed logins
 <ul>
  <li>old behaviour (since 2.0 to 2.3.6.1): 0 = disabled / 1 = enabled</li>
  <li>new behaviour (since 2.3.7 - ) 0 = disabled / >0 = blocking time in minutes (enabled)</li>
 </ul>
</dd>
<dt>template</dt>
<dd>name of the template directory. <b>Gone</b> with version 2.1. replaced by <i><b>theme</b></i>.</dd>
<dt>terms_of_use_agreement</dt>
<dd>whether unregistered users have to agree to terms of use in order to post messages or register</dd>
<dt>terms_of_use_url</dt>
<dd>URL of the terms of use</dd>
<dt>text_maxlength</dt>
<dd>maximum number of characters in messages</dd>
<dt>text_word_maxlength</dt>
<dd>maximum number of characters of words in messages</dd>
<dt>theme</dt>
<dd>name of the theme directory (since version 2.2).</dd>
<dt>threads_per_page</dt>
<dd>number of threads displayed per page</dd>
<dt>time_difference</dt>
<dd>difference between server and forum time in minutes</dd>
<dt>time_zone</dt>
<dd>time zone identifier to set the time zone used by all date/time functions; the list of valid identifiers is available in the List of Supported Timezones; optional, requires PHP > 5.2.0; since version 2.1</dd>
<dt>upload_images</dt>
<dd>image upload (0=disabled, 1=enabled for mods and admins, 2=enabled for registered usersonly, 3=enabled for all)</dd>
<dt>upload_max_img_height</dt>
<dd>maximum height of uploaded images in pixels</dd>
<dt>upload_max_img_size</dt>
<dd>maximum file size of uploaded images in kb</dd>
<dt>upload_max_img_width</dt>
<dd>maximum width of uploaded images in pixels</dd>
<dt>uploads_per_page</dt>
<dd>maximum width of uploaded images in pixels</dd>
<dt>user_area_access</dt>
<dd>Accessibility of the user area for administrators and moderators (0), for registered users only (1) or for all visitors of the forum (2).</dd>
<dt><s>user_area_public</s></dt>
<dd>Accessibility of the user area for all users (1) or for registered users only (0). <b>Gone</b> with version 20220803.1. Replaced by <i><b>user_area_access</b></i>.</dd>
<dt>user_edit</dt>
<dd>editing own postings disabled (0), enabled for registered users (1), enabled for all users (2)</dd>
<dt>user_edit_if_no_replies</dt>
<dd>Whether own postings can be edited only if there are no replies yet (1) or can be edited with replies (0).</dd>
<dt>username_maxlength</dt>
<dd>maximum number of characters in user names</dd>
<dt>users_per_page</dt>
<dd>number of users displayed per page</dd>
<dt><s>version</s></dt>
<dd>Version of the forum installation. This setting moved away from the settings.</dd>
<dt>very_deep_reply</dt>
<dd>from which level (number) a reply is handeled as "very deep reply" (affects the indentation)</dd>
</dl>