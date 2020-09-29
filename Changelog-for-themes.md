## Version 2.4.22

- the template `main.tpl` got an additional link to top of the page in the right footer menu; additionally the two RSS-links was separated into two list items ([line 82 and following](https://github.com/ilosuna/mylittleforum/blob/2.4.22/themes/default/main.tpl#L82))
- in correlation with that a few changes occured in the CSS code (`style.css`: lines [84 (removed padding)](https://github.com/ilosuna/mylittleforum/blob/2.4.22/themes/default/style.css#L84) and [109 (added selector `#footermenu li a.rss`)](https://github.com/ilosuna/mylittleforum/blob/2.4.22/themes/default/style.css#L109), same but minified rules in `style.min.css`: lines [60](https://github.com/ilosuna/mylittleforum/blob/2.4.22/themes/default/style.min.css#L60) and [76](https://github.com/ilosuna/mylittleforum/blob/2.4.22/themes/default/style.min.css#L76))
- the subtemplates `entry.inc.tpl` (in [line 50](https://github.com/ilosuna/mylittleforum/blob/2.4.22/themes/default/subtemplates/entry.inc.tpl#L50)), `thread.inc.tpl` (in [line 68](https://github.com/ilosuna/mylittleforum/blob/2.4.22/themes/default/subtemplates/thread.inc.tpl#L68)) and `thread_linear.inc.tpl` (also in [line 68](https://github.com/ilosuna/mylittleforum/blob/2.4.22/themes/default/subtemplates/thread_linear.inc.tpl#L68)) got an additional link to top of the page in the options menu (bookmark handling, editing or deleting the entry and so on) located usually below the entry; see therrefore also the addition of the rule for `#footermenu a.go-to-top-link` [in style.css (lines 111 and 112)](https://github.com/ilosuna/mylittleforum/blob/2.4.22/themes/default/style.css#L111) and [in style_min.css (line 77)](https://github.com/ilosuna/mylittleforum/blob/2.4.22/themes/default/style.min.css#L77)
- because of the added backup functions for subscriptions and tags two new links was added in the link list of the backup page in the admin area ([code line 878](https://github.com/ilosuna/mylittleforum/blob/2.4.22/themes/default/subtemplates/admin.inc.tpl#L878), links for backup modes 11 and 12 at the end of the line)

## Version 2.4.20

- Because of the added checks for the CSRF-token for the calls to delete one or more postings, a few templates (entry.inc.tpl, index.inc.tpl, index_table.inc.tpl, thread.inc.tpl, thread_linear.inc.tpl) was changed to add the token to the calls. Please search for `{$CSRF_TOKEN}` in the [view of changed places](https://github.com/ilosuna/mylittleforum/commit/a5e675172224f0a6fa7e86d1215ee0230f305ad6) to locate the exact places you have to change in your own theme. You will not be able to delete a posting without adapt these changes! 

## Version 2.4.19

- To ensure the correct height of an image in the Ajax-preview the height is set to `auto` [in the CSS files](https://github.com/ilosuna/mylittleforum/pull/447/files).
- The settings section in the admin.inc.tpl got a new variable name. Previous variable `$settings` is now named `$edSet`. See the details in [the file tab of pull request 449](https://github.com/ilosuna/mylittleforum/pull/449/commits/20e3cd57746ea7bc7af2cd1761b2ce2fed704cb3#diff-59c64e258fd11781b8bba0dc9b7a9550).

## Version 2.4.18

- The CSS of the default theme got one update to prevent the thumbnail images in a posting to take the full height of the posting. The relevant [changes are accessible](https://github.com/ilosuna/mylittleforum/pull/442/files) in pull request #442.

## Version 2.4.17

- The [`user_edit.inc.tpl` got a new table row](https://github.com/ilosuna/mylittleforum/pull/434/files#diff-1dd655b955de2b3dab384e015d8b916f) with a link to a close-account-function. The function itself causes [a new template named `user_remove_account.inc.tpl`](https://github.com/ilosuna/mylittleforum/pull/434/files#diff-7ea91132ac5c35153064a30d2941001a).
- We forgot to remove a password confirmation field from the change-password-function in [the template `user_edit_pw.inc.tpl`](https://github.com/ilosuna/mylittleforum/pull/435/files#diff-000ed51be673101c90633f5d3c090121).
- We removed a pair of classes from several form fields in the admin panel. Changes apply to [the template `admin.inc.tpl`](https://github.com/ilosuna/mylittleforum/pull/437/commits/f266b153f78c43bce8c7719049046e57cb91cd0b#diff-59c64e258fd11781b8bba0dc9b7a9550).
- The addition of two links for resetting the acceptance to the terms of use and/or the data privacy statement applies also to [the `admin.inc.tpl`](https://github.com/ilosuna/mylittleforum/pull/430/files#diff-59c64e258fd11781b8bba0dc9b7a9550).
- To list the possible new requirements for the password strength, changes to the templates [`register.inc.tpl`](https://github.com/ilosuna/mylittleforum/pull/438/files#diff-72ea91e0ed86b6c84082539a7a9dee3b) and [`user_edit_pw.inc.tpl`](https://github.com/ilosuna/mylittleforum/pull/438/files#diff-000ed51be673101c90633f5d3c090121) are necessary. 

## Version 2.4.15 and 2.4.16

No new changes in the default theme.

## Version 2.4.14

- Several forms in [the admin template got hidden fields](https://github.com/ilosuna/mylittleforum/commit/98140cac40f5e200516fcf0838f0b049367aeed9#diff-59c64e258fd11781b8bba0dc9b7a9550) for CSRF-tokens. This is to prevent attacks from other browser tabs. The form fields are *mandatory*. The values from forms will not be processed without the CSRF-token fields.
- Because of the new possibility to [make the password input visible in the registration form](https://github.com/ilosuna/mylittleforum/commit/f17271221bc92a505ee6e4c9d8f64da1f7aeed5d#diff-72ea91e0ed86b6c84082539a7a9dee3b), the second password field for the confirmation of the password was removed and the following form fields got new, lower tab indexes.
- To show a message about an processed unsubscription from a forum entry we introduced [a new subtemplate named  `posting_unsubscribe.inc.tpl`](https://github.com/ilosuna/mylittleforum/commit/29cd188b8b56e6b5dc6d416006354a107a8f883e#diff-686c5e672675d0bab92839d51a239f7e).

## Version 2.4.13

- The names of several form fields in the registration and the posting form are built dynamically from now on. Because of that the name attributes of these fields are variables in the templates. Additionally a few fields of the registration form changed their order to prevent an issue with the Firefox browser (the password fields follows now immediately after the user name field). See therefore …
    - … the related [changes in `posting.inc.tpl`](https://github.com/ilosuna/mylittleforum/pull/387/files#diff-a2db8c7539ab2bcae8e4f9ffe4a92e28)
    - … the related [changes in `register.inc.tpl`](https://github.com/ilosuna/mylittleforum/pull/387/files#diff-72ea91e0ed86b6c84082539a7a9dee3b)

## Version 2.4.11

- The new template `user_agreement.inc.tpl` contained [an error in the allocation of the variable for the URL of the terms of use agreement](https://github.com/ilosuna/mylittleforum/pull/381/files). Instead the correct URL the one for a data privacy statement got included. If there was no URL for a privacy statement, the user saw a blank page in the iframe when the user had to agree to a terms of use agreement.
- There was an orphan underscore in [line 85 of the file `admin.inc.tpl`](https://github.com/ilosuna/mylittleforum/pull/380/files#diff-59c64e258fd11781b8bba0dc9b7a9550R85). It's very unlikely, that one copied this char to an own theme but for the sake of completeness …

## Version 2.4.10

- added a new template for the output of an external document (currently the data privacy statement or the terms of use) [named `subtemplates/user_agreement.inc.tpl`](https://github.com/ilosuna/mylittleforum/blob/master/themes/default/subtemplates/user_agreement.inc.tpl)
- added a rule for setting the height of the iframe in the new template in the files [`style.css` (line 167)](https://github.com/ilosuna/mylittleforum/blob/master/themes/default/style.css#L167) and [`style.min.css` (line 119)](https://github.com/ilosuna/mylittleforum/blob/master/themes/default/style.min.css#L119)
- changed the order of elements in [the HTML-header in `main.tpl`](https://github.com/auge8472/mylittleforum/blob/84412bf121429915558f3b4980f08a64b5135580/themes/default/main.tpl#L4) the meta element for the charset and the title element interchanged their order
- added the section for the data privacy statement in the settings view [in `subtemplates/admin.inc.tpl` (lines 80 to 83)](https://github.com/auge8472/mylittleforum/blob/0cf2ac96abf3d3ae554a098a648bb007972db450/themes/default/subtemplates/admin.inc.tpl#L80)
- several changes because of the data privacy statement code in the posting form in `subtemplates/posting.inc.tpl`
    - added [a hidden input in the lines 73-75](https://github.com/auge8472/mylittleforum/blob/0cf2ac96abf3d3ae554a098a648bb007972db450/themes/default/subtemplates/posting.inc.tpl#L73)
    - added the variable `$data_privacy_agreement` to [the if-condition in line 235](https://github.com/auge8472/mylittleforum/blob/0cf2ac96abf3d3ae554a098a648bb007972db450/themes/default/subtemplates/posting.inc.tpl#L235)
    - added the necessary [form elements for agreeing to the data privacy statement](https://github.com/auge8472/mylittleforum/blob/0cf2ac96abf3d3ae554a098a648bb007972db450/themes/default/subtemplates/posting.inc.tpl#L261) in lines 261-266
   - reset the values of the attribute tabindex for the form elements that follows the new block in the lines [278](https://github.com/auge8472/mylittleforum/blob/0cf2ac96abf3d3ae554a098a648bb007972db450/themes/default/subtemplates/posting.inc.tpl#L278) and [284](https://github.com/auge8472/mylittleforum/blob/0cf2ac96abf3d3ae554a098a648bb007972db450/themes/default/subtemplates/posting.inc.tpl#L284)
- several changes because of the data privacy statement code in the registration form in `subtemplates/register.inc.tpl`
    - added the necessary [form elements for agreeing to the data privacy statement in the lines 41-44](https://github.com/auge8472/mylittleforum/blob/0cf2ac96abf3d3ae554a098a648bb007972db450/themes/default/subtemplates/register.inc.tpl#L41)
   - reset the values of the attribute tabindex for the form elements that follows the new block in the lines [50](https://github.com/auge8472/mylittleforum/blob/0cf2ac96abf3d3ae554a098a648bb007972db450/themes/default/subtemplates/register.inc.tpl#L50), [53](https://github.com/auge8472/mylittleforum/blob/0cf2ac96abf3d3ae554a098a648bb007972db450/themes/default/subtemplates/register.inc.tpl#L53) and [56](https://github.com/auge8472/mylittleforum/blob/0cf2ac96abf3d3ae554a098a648bb007972db450/themes/default/subtemplates/register.inc.tpl#L56)

## Version 2.4.9

Mouse cursor pointer is added to hovered label elements.

`label { cursor:pointer; }`

## Version 2.4.8

- added hidden input fields for CSRF-tokens to the templates [`user_edit.inc.tpl`](https://github.com/ilosuna/mylittleforum/blob/fa9375033aca0978959befdf9b52208d0120f8fd/themes/default/subtemplates/user_edit.inc.tpl#L14), [`user_edit_email.inc.tpl`](https://github.com/ilosuna/mylittleforum/blob/fa9375033aca0978959befdf9b52208d0120f8fd/themes/default/subtemplates/user_edit_email.inc.tpl#L15) and [`user_edit_pw.inc.tpl`](https://github.com/ilosuna/mylittleforum/blob/fa9375033aca0978959befdf9b52208d0120f8fd/themes/default/subtemplates/user_edit_pw.inc.tpl#L13).

## Version 2.4.7

### Add new HTML elements and CSS class for honey pots, pull request #305

For spam protection, new text fields are added to the forms that should be invisible.

- new [hidden field for CSRF-token](https://github.com/ilosuna/mylittleforum/blob/4354f5b6510321867b20e07e44e0ba115fc8ee4b/themes/default/subtemplates/posting.inc.tpl#L51) in `posting.inc.tpl`
- [new](https://github.com/ilosuna/mylittleforum/blob/2.4.7/themes/default/subtemplates/posting.inc.tpl#L87) [fields](https://github.com/ilosuna/mylittleforum/blob/4354f5b6510321867b20e07e44e0ba115fc8ee4b/themes/default/subtemplates/posting.inc.tpl#L97) for honeypots in `posting.inc.tpl`, made invisible with the new CSS rule for `form p.hp`
- [new](https://github.com/ilosuna/mylittleforum/blob/4354f5b6510321867b20e07e44e0ba115fc8ee4b/themes/default/subtemplates/register.inc.tpl#L22) [fields](https://github.com/ilosuna/mylittleforum/blob/4354f5b6510321867b20e07e44e0ba115fc8ee4b/themes/default/subtemplates/register.inc.tpl#L28) for honeypots in `register.inc.tpl`, made invisible with the new CSS rule for `form p.hp`
- tabindices for all form fields [in `register.inc.tpl`](https://github.com/ilosuna/mylittleforum/blob/2.4.7/themes/default/subtemplates/register.inc.tpl#L28)
- `form p.hp { display: none; }` new introduced rule block

## Version 2.4.6

### Changed structure in the latest postings list, pull requests #266, #269

A shortened example for a list item *before the change* …

``` html
<li><a href="index.php?id=#1"><span class="read">Subject line</span><br />date of the entry</a></li>
```

… and *after the change*.

``` html
<li><a href="index.php?id=#1" class="read"><span class="entry-title">Subject line</span><br /><span class="entry-date">date of the entry</span></a></li>
```

Additionally the blocks of the bottombar of the table view in `index_table.inc.tpl` got the same structure of Ids and classes as the structure in the sidebar of the thread view exists. This changes caused on their part changes in the CSS-files.

- `#sidebar`, new: `width: 13em`
- `#latest-postings`, removed: `width: 13em`, changed: `margin: 0 0 20px 20px` => `margin: 0 0 20px 0`
- `#tagcloud`, removed: `width: 13em`, changed: `margin: 0 0 20px 20px` => `margin: 0 0 20px 0`
- `#modmenu`, removed: `width: 13em`, changed: `margin: 0 0 20px 20px` => `margin: 0 0 20px 0`
- `#latest-postings ul`, new: `max-width: 100%`
- `#latest-postings li a`, removed: `font-size:0.82em`, new: `background-color: #f0f0f0`, changed: `padding:3px 5px 3px 5px` => `padding:3px 5px`
- `#latest-postings li a:visited, #latest-postings li a.read`, new introduced rule block
- `#latest-postings li a:visited .entry-title, #latest-postings li a.read .entry-title`, new introduced rule block
- `#latest-postings li a:hover`, enhanced to `#latest-postings li a:focus, #latest-postings li a:hover`
- `#latest-postings li a:focus .entry-title,#latest-postings li a:hover .entry-title`, new introduced rule block
- `#latest-postings li a .entry-date,#latest-postings li a.read .entry-date`, new introduced rule block
- `#latest-postings li a span`, removed rule block

### Bugfix for meta elements, deduplication of title-attributes, pull request #267

The author of #267 is [Romchik](https://github.com/Romchik)

- `themes\default\main.tpl`, [bug fix for meta elements](https://github.com/ilosuna/mylittleforum/pull/267/files#diff-1d2e3b86982aa0ad257650fc6800d50c)
- `includes/index.inc.tpl`, [deduplicated title-attribute](https://github.com/ilosuna/mylittleforum/pull/267/files#diff-8ac18e3b28040c10d86c2d89afbda25bL45)
- `includes/index_table.inc.tpl`, [deduplicated title-attribute](https://github.com/ilosuna/mylittleforum/pull/267/files#diff-8ac18e3b28040c10d86c2d89afbda25bL45)

### Pull request #270

- `#bottombar:not(.js-display-fold) h3.sidebar`, new introduced rule block
- `#bottombar p.tagcloud`, removed rule block
- `#bottombar p.tagcloud strong`, removed rule block
- `#bottombar #tagcloud p`, new introduced rule block, replacement for `#bottombar p.tagcloud` and `#bottombar p.tagcloud strong`
- `#bottombar .latestposts`, removed rule block
- `#bottombar .latestposts li`, removed rule block
- `#bottombar .latestposts a`, removed rule block