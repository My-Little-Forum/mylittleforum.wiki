## Preamble

This list is an aide memoire to *the project team members*.

## Steps to take

- Add database-statements (`CREATE`, `INSERT` and so on) to the files `install.sql` and `update.sql` (if necessary).
- Check the code for the installation and update for completeness.
    - list of changed files
    - new entry in the arrays of version numbers that have to be actualised
    - code to execute the database queries (if necessary)
- Add the list of new features, fixed bugs and actualised plugins to the file `CHANGELOG`.
- Add the version number and the release date to the file `index.php`, line 10 (` * @version …`).
- Add the pure version number to the file `config/VERSION` (since version 2.3.99.1, **no linebreak**).
- Create a git tag with the version number after committing the above mentioned changes and submitting it to Github.The format was "2.x[.x]" before version 2.5 and is from then on the date  with a trailing consecutively number after a dot (example: "20220501.0") that starts counting from "1" again every day
- Create a new release entry on Github from the just now created tag.
    - use version number from the tag
    - add a header, use the format of the present release entries
    - list the features, bug fixes and updates, use therefore the file `CHANGELOG` as source
- Transfer the list of bug fixes, features and updates (in that order) to the wiki page [Changelog](https://github.com/ilosuna/mylittleforum/wiki/Changelog).
- Add notices about the theme related changes to the wiki page [Changelog for themes](https://github.com/ilosuna/mylittleforum/wiki/Changelog-for-themes)
- Create an entry for the new release in [the project forum](https://mylittleforum.net/forum/).
