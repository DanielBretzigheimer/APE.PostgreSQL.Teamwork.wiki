![extended functions](http://imgur.com/zepPb1T.png)

## Create a new dump
This option can be used to create a dump from the current database. This is useful if you want to create your own diff with special statements which can't be created by the APE.PostgreSQL.Teamwork tool.

## Open diff path
This will open a new explorer at the current database path which contains all diffs, dumps, and undodiffs.

## Check sql files for errors
Use this option to check your diff and undo diff files for SQL errors. It will find syntax and logic errors. 

**ATTENTION**: It wont check if your SQL works when the database contains data (e.g. adding a new "NOT NULL" column without default value will cause an error if the table contains data)

## Remove database
This will remove the database from the APE.PostgreSQL.Teamwork tool. It will **NOT** delete the database.

## Reset database
This will remove all data and structure from the database. It will also reset the APE.PostgreSQL.Teamwork schema inside the database (all history will be lost). It will automatically reset the database version to 0 and allows a clean database by importing all versions afterwards.

**ATTENTION**: This can't be undone. After the deletion of the database all your data is gone and all not previously exported database structure changes are also gone!

## Undo changes
This option can be used to remove all changes from your database to the current version. E.g.: You are on version 10 and created a new table. If you would export now, the table will be exported. If you undo your changes and export afterwards there should be no changes to export. 

**ATTENTION**: This function can't undo all changes and should be used with caution.

## Edit/Save
This will allow you to edit the database settings and save them afterwards.

# Database Settings
The database settings define all data which is needed by the APE.PostgreSQL.Teamwork tool.

## Version
The version of the database is stored in itself. It is a read only field and should only be modified by the button on its right in special cases. The button will reduce the version by one (manually increasing the version should never be needed), but it will **NOT** execute a undo diff.

**ATTENTION**: If you only want to go one version further or back use the [import window](https://github.com/DanielBretzigheimer/APE.PostgreSQL.Teamwork/wiki/Import-Window).

### When to reduce the database version
1. If you exported database changes and notice afterwards that they are not correct. (You can delete your diff, dump and undodiff file manually and reduce the version by one, but this should only be done if no other user has already made an import. In this case create a new version which will undo your changes!)
2. A database version (diff, dump, undodiff) was deleted by another user. Stay in mind: If this happens someone made a mistake and should be informed that this should not happen.

## Database name
The name of the PostgreSQL database. This should only be renamed when the database is also renamed. Don't use this to manage different databases, rather [create a new database](https://github.com/DanielBretzigheimer/APE.PostgreSQL.Teamwork/wiki/Usage#add-database).

## Path
The path of the database diff, dump and undodiff files. This should only be used when the folder is changed on the file system. Don't use this to manage different databases, rather [create a new database](https://github.com/DanielBretzigheimer/APE.PostgreSQL.Teamwork/wiki/Usage#add-database). Changing this to a location where the file contents are different will cause a corruption of the database!
