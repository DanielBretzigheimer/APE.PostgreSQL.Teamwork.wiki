![import window](http://imgur.com/qCMoIKB.png)
The import window allows you to further adjust your database version. You can see your databases current version and can select a target version. The default target version is the highest possible version. The file list shows you all diff, dump or undo diff files which will be executed to get to the target version and shows you the amount of queries inside of them.

# Upgrade and Downgrade
Select the version you want to up- or downgrade to by choosing a version from the drop down menu. After you have chosen a version the software automatically searches for all files which needs to be executed. Start the up- or downgrade by clicking the button with the "Play" icon.

# Files
On the left side is a list which contains all files which needs to be executed to get to the target version. The file name and the amount of queries is displayed. When a file is selected the right part of the view shows all SQL statements of the selected file. The Statements are separated and only a summary for each is shown. To see the whole statement, it can be expanded (this saves place when having long statements like functions).
![import window with file](http://imgur.com/OmcUUbN.png)

## Context Menu
![import window with file context menu](http://imgur.com/Xh0qRPf.png)
Each file can be selected and has four options. Multi select is also working!
1. Execute file(s)
Executes all selected files, but stay in mind that this can cause errors when not executing the files in the correct order because some statements could depend on previous files. This option also removes the file from the files to apply to get to a version, so it wont be executed twice.

**ATTENTION**: Only execute files if you know what you are doing. This can corrupt the database.

2. Open file(s)
Opens all selected files in the default application for .sql files. For the best experience change your default application to something like [Notepad++](https://notepad-plus-plus.org/). Changes you made in an editor are not automatically loaded by the APE.PostgreSQL.Teamwork tool (see 3. Refresh file(s) for this case).

3. Refresh file(s)
Loads all selected files new from the file system, which can be useful if you changed a SQL file after the start of the APE.PostgreSQL.Teamwork tool.

4. Mark as executed
Marks all selected files as executed for the APE.PostgreSQL.Teamwork tool **without** executing them. Use this if the changes of the file are already in your database but stay in mind that this can corrupt the database. Use it with caution.

![import window with statement context menu](http://imgur.com/tTs76uS.png)
Each statement can be copied via the context menu. Afterwards the SQL can be executed manually. If the whole file was executed manually you can use option 4 of a file (Mark as executed).