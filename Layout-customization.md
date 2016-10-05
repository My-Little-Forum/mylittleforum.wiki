my little forum uses [Smarty](http://www.smarty.net/) as template engine. The template files are stored in the directory `templates/default`. The main structure can be changed by editing the files `main.tpl` (HTML with Smarty tags) and `style.css` (CSS). The path to the `style.css` must be corrected in the `main.tpl`, because the default path points to the `style.min.css`!

## Recommended way

Because of the fact, that the default theme will be overwritten in every case of an update of the forum script, it is recommended, to copy the default theme into a new directory **beside** the default theme and make all changes to the copied one. Until the rework is done, you as the administrator can set the new, unready theme as your own theme in your user settings. The forums output for all visitors except you will displayed with the default theme.

## Links

- [Smarty For Template Designers](http://www.smarty.net/manual/en/smarty.for.designers.php)