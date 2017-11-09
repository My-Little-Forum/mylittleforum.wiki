## Version 2.4.6

### Pull requests #266, #269

We changed the elements structure of the list of latest entries for both, the [thread view](https://github.com/ilosuna/mylittleforum/pull/269/files#diff-8ac18e3b28040c10d86c2d89afbda25b) and the [table view](https://github.com/ilosuna/mylittleforum/pull/269/files#diff-8c842b5d3f3b7ee6cc5e9dc466df2f44). The goal was to tie the rules for visited entries to the link and it's children instead to only one of the children (the span for the entrys subject). The subjects `span` got a class named `.entry-title` and the entrys date got an own span with the class `.entry-date`. Additionally the blocks of the bottombar of the table view in `index_table.inc.tpl`got the same structure of Iids and classes as the structure in the sidebar of the thread view exists. Take therefore account of the ids `#latest-postings`, `#tagcloud` and `#modmenu` in the changes in this file.

A shortened example for a list item *before the change*.

``` html
<li><a href="index.php?id=#1"><span class="read">Subject line</span><br />date of the entry</a></li>
```

A shortened example for a list item *after the change*.

``` html
<li><a href="index.php?id=#1" class="read"><span class="entry-title">Subject line</span><br /><span class="entry-date">date of the entry</span></a></li>
```

This changes causes on their part changes in the CSS-files. The rules for the links of the list items (see [line 126 and following in style.css](https://github.com/ilosuna/mylittleforum/pull/269/files#diff-51478e512ed2565daefb7d55672ffaf0R126) and [line 88 and following in style.min.css](https://github.com/ilosuna/mylittleforum/pull/269/files#diff-66ddf45ac70a690de79a85c6058b533bR88)) changed more or less completely. Rules for visited and focused links and their child elements was added.

Because of the introduction of the ids for the blocks in the bottombar, the rules for these blocks had to be altered. In the sidebar of the thread view the width of the bar itself is actually limited to `13em` but the bottombar of the table view takes the whole width of the page content. To meet the requirements of both views we moved the width limit from the individual blocks to [their container `#sidebar`](https://github.com/ilosuna/mylittleforum/pull/269/files#diff-66ddf45ac70a690de79a85c6058b533bL78), removed the width definition and the left margin from the individual blocks (see [`#latest-postings` as an example](https://github.com/ilosuna/mylittleforum/pull/269/files#diff-66ddf45ac70a690de79a85c6058b533bL83), same for `#tagcloud` and `#modmenu`). As last [the ruleset for `#latest-postings ul`](https://github.com/ilosuna/mylittleforum/pull/269/files#diff-66ddf45ac70a690de79a85c6058b533bL86) got a maximal width of 100%.

### Pull request #267

The author of #267, [Romchik](https://github.com/Romchik) fixed a bug [in the `main.tpl`](https://github.com/ilosuna/mylittleforum/pull/267/files#diff-1d2e3b86982aa0ad257650fc6800d50c), meta element for not spraying referrers to everywhere. Furthermore he removed a double occurence of title attributes [in `index.inc.php`](https://github.com/ilosuna/mylittleforum/pull/267/files#diff-8ac18e3b28040c10d86c2d89afbda25bL45) and [in `index_table.inc.php`](https://github.com/ilosuna/mylittleforum/pull/267/files#diff-8ac18e3b28040c10d86c2d89afbda25bL45).

### Pull request #270

In pr #270 we removed a few rules which became obsolete (see [line 161 and following in `style.css`](https://github.com/ilosuna/mylittleforum/pull/270/files#diff-51478e512ed2565daefb7d55672ffaf0L161) and [line 114 and following in `style.min.css`](https://github.com/ilosuna/mylittleforum/pull/270/files#diff-66ddf45ac70a690de79a85c6058b533bL114)) with the pr #269 (see [above](#pull-requests-266-269)). Additionally we changed the ruleset for the main header of the bottombar, when the bar is open (in [style.css](https://github.com/ilosuna/mylittleforum/pull/270/files#diff-51478e512ed2565daefb7d55672ffaf0R158) and in [style.min.css](https://github.com/ilosuna/mylittleforum/pull/270/files#diff-66ddf45ac70a690de79a85c6058b533bR111)) and included a small cleanup in `style.css` in the lines [146](https://github.com/ilosuna/mylittleforum/pull/270/files#diff-51478e512ed2565daefb7d55672ffaf0L146) and [154](https://github.com/ilosuna/mylittleforum/pull/270/files#diff-51478e512ed2565daefb7d55672ffaf0L154).