## About my little forum

my little forum is a simple PHP and MySQL based internet forum that displays the messages in classical threaded view (tree structure). It is Open Source licensed under the GNU General Public License. The main claim of this web forum is simplicity. Furthermore it should be easy to install and run on a standard server configuration with PHP and MySQL.

## Demo and project discussion forum

* https://mylittleforum.net/forum/

## Features

* Usenet like threaded tree structure of the messages
* Different views of the threads possible (classical, table, folded)
* Categories and tags
* BB codes and smilies
* Image upload
* Avatars
* RSS Feeds
* Template engine (Smarty)
* Different methods of spam protection (can be combined: graphical/mathematical CAPTCHA, wordfilter, IP filter, Akismet, Bad-Behavior, Stop Forum Spam)
* Localization: language files, time zone and UTF-8 support (see current version for already available languages)
* since version 20220508.1 (2.5.0) support for storing data in utf8mb4 in the database (brings emoji-support 🎉)

## What is it (not)?

my little forum is no common bulletin board! Basic differences to common bulletin boards are:

* The messages are displayed in a threaded tree structure (even though there are different ways to display the messages - bulletin board like as well).
* On the main page all current threads are displayed directly (no clicking through sub-forums necessary; selecting single categories is possible).

These features are advantageous for more serious or technical discussions where the relationship between the messages is important (who replied to whom). In many cases, however, bulletin boards with linear display of the messages are more popular.

## Developers and supporters

* [Mark](http://mark.hoschek.com/) (alias Alex): project initiator, php coding (Github: [ilosuna](https://github.com/ilosuna))
* [Auge](http://www.auge8472.de/): php coding and [template design](https://projekt-mlf.de), forum moderator (Github: [auge8472](https://github.com/auge8472))
* [Micha](https://software.applied-geodesy.org/): JavaScript and php coding, forum moderator (Github: [loesler](https://github.com/loesler))
* [Alfie](http://bebac.at/): patcher, forum moderator (Github: [Helmut01](https://github.com/Helmut01))
* [Robert](http://www.bttr-software.de/): patcher, forum moderator (Github: [bttrx](https://github.com/bttrx))

For a complete list of contributors see [Github's project contributors page](https://github.com/ilosuna/mylittleforum/graphs/contributors).

## Other resources used in my little forum

Thanks to the authors and development communities of the following resources used in my little forum:

* Template engine: [Smarty](http://www.smarty.net/)
* Smarty plugin to display the threads (recursion): [compiler.defun-plugin](http://lammfellpuschen.de/compiler.defun/)
* BBCode Parser Class: [BBCode Parser Class](http://www.christian-seiler.de/projekte/php/bbcode/index_en.html)
* Syntax highlighter: [GeSHi Generic Syntax Highlighter](http://qbnz.com/highlighter/)
* ~~Bad-Behavior spam protection~~ was removed with MLF version 20240729.1 because the project seems to be abandoned
* Akismet spam protection PHP class: [PHP Akismet Class](http://miphp.net/blog/view/new_akismet_class)
* Stop forum spam protection: [stopforumspam.com](http://stopforumspam.com)
* Icons: ~~Silk Icons~~ was replaced by [own SVG icons](https://github.com/My-Little-Forum/Classic-Icons) which at least tries to aim the look of Silk Icons
* Bayes based spam detection: [B8](https://nasauber.de/opensource/b8/)
