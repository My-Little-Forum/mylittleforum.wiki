## 2.3.4 (2015-02-08)

- Security vulnerability fix: http://mylittleforum.net/forum/index.php?id=8182
- Smarty update (3.1.21)
</ul>

## 2.3.3 (2014-04-10)

- bugfix in posting.inc.php: http://mylittleforum.net/forum/index.php?id=7576
- JavaScript bugfix: http://mylittleforum.net/forum/index.php?id=7612
- language file bugfixes http://mylittleforum.net/forum/index.php?id=7621, http://mylittleforum.net/forum/index.php?id=7175
- Smarty updated (3.1.17)</li>

## 2.3.2 (2013-11-24)

- language bug fix: http://mylittleforum.net/forum/index.php?id=7077
- theme switch bug fix: http://mylittleforum.net/forum/index.php?id=7345
- Smarty updated (3.1.15)
- Bad Behavior updated (2.2.14)
- Swedish language file added

## 2.3.1 (2012-12-01)

- JavaScript fix: http://mylittleforum.net/forum/index.php?id=6718
- Stop Forum Spam (http://www.stopforumspam.com/) implemented
- list spam feature implemented
- Smarty updated (3.1.12)
- Bad Behavior updated (2.2.11)
- GeSHi updated (1.0.8.11)
- set default time zone to UTC to prevent generating a E_NOTICE

## 2.3 (2011-09-01)

- Smarty updated (3.0.8)
- Bad Behavior updated (2.0.44)
- GeSHi updated (1.0.8.10)
- fixed this bug: http://mylittleforum.net/forum/index.php?id=5787
- minor JavaScript modifications
- possibility of akismet spam checking of posts by registered users added
- added administration options to user profile page

## 2.2.8 (2011-03-08)

- the timestamp is exclusively fetched from the database server now
  (http://mylittleforum.net/forum/index.php?id=5706)
- imagecopyresized() replaced by imagecopyresampled()
- minor modifications in stringparser_bbcode class to prevent deprecated and
  strict standards warning in PHP 5.3
- image-code is directly included into message after upload
- BBCode size button can now be deactivated

## 2.2.7 (2010-11-21)

- minor CSS and JavaScript modifications
- Chinese and Croatian language files updated

## 2.2.6 (2010-07-10)

- minor template bug fixed (bbcode button "image" was displayed even if
  disabled)
- rss feed uses cached entry data now
- control characters filter for rss feed implemented

## 2.2.5 (2010-06-21)

- Template bug fixed (http://mylittleforum.net/forum/index.php?id=5000)