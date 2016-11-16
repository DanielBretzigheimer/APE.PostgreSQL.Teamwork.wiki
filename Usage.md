# Add Database
* Create a new PostgreSQL Database
* Open the tool and click the "add" button in the lower right corner
* The add database popup is shown
* Select the database from the drop down menu
* Select a directory to which the diff files are exported
* Click the "OK" button
* The popup closes and the overview shows the database you have added
* Your database should no contain a new schema which is called "APE.PostgreSQL.Teamwork"
* The selected folder should contain the dump "0001.dump.sql"

![empty overview](http://imgur.com/JoFH38z.png)
![add database](http://imgur.com/putVpww.png)
![overview](http://imgur.com/DXaSCIO.png)

# Functions
![standard functions](http://imgur.com/oDSHGUN.png)

## Export
* Change the structure of your database
* Press the "Export" button (only available if the database version is up to date)
* A new window will open which shows you the content of the diff and undo diff file

## Import
* Press the "Import" button (only visible if changed files where found)
* A popup will open which asks if you want to upgrade to the new version
* Click the "Yes" button