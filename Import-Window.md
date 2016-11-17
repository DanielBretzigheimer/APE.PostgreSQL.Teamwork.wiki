The import window allows you to further adjust your database version. You can see your databases current version and can select a target version. The default target version is the highest possible version. The file list shows you all diff, dump or undo diff files which will be executed to get to the target version and shows you the amount of queries inside of them.

# Upgrade and Downgrade
Select the version you want to up- or downgrade to by choosing a version from the drop down menu. After you have chosen a version the software automatically searches for all files which needs to be executed. Start the up- or downgrade by clicking the button with the "Play" icon.

# Files
On the left side is a list which contains all files which needs to be executed to get to the target version. The file name and the amount of queries is displayed. When a file is selected the right part of the view shows all SQL statements of the selected file. The Statements are separated and only a summary for each is shown. To see the whole statement, it can be expanded (this saves place when having long statements like functions).

## Context Menu
Each file has four options:
1. Execute file(s)
2. Open file(s)
3. Refresh file(s)
4. Mark as executed

Each statement can be copied via the context menu.