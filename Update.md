## Preparation

Check your forum for the currently installed version. Got to admin area=>update and look for the "actual version" (actual installed version). Compare your version with the [actual available release](https://github.com/ilosuna/mylittleforum/releases/latest). If a newer version is available, download and unzip it on your computer.

## The update process in itself

1. Load the files `update/update_2.x_2.3.php` and `update/update.sql` up to the server.
1. Open the page admin area=>settings and disable the forum.
1. Open the page admin area=>update. Now you should see the link to the update-file.
1. Follow the link. The script applies in a first step the database changes.
1. When no errors occur, you'll see now a list of all directories and files, that have to be updated or replaced.
    1. Update the directories and files.
    1. *Special case __plugins__*: If the developers of a plugin changes the file structure of their software, it could be, that files got renamed or removed from the project. To prevent your plugin directories to get crowded with obsolete files over several updates, you should –when updating– delete the old directory of the plugin on the server and upload the new plugin directory from the new version to the server.
1. Delete the content of the directory `templates_c` from the server. The directory contains the cached precompiled templates from the last requests with the (now) old version. These precompiled files are outdated and will be replaced one by one with the next requests for the different forum pages.
1. Enable the forum again in the settings (admin area=>settings).

## Post-processing

Delete the files `update/update_2.x_2.3.php` and `update/update.sql` from the server.