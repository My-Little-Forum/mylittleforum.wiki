## Version 2.4.9

### Mouse cursor pointer is added to hovered elements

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