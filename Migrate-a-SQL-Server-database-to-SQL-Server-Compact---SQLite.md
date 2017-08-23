This page demonstrates how to migrate a SQL Server database to SQL Server Compact or SQLite.

### Add SQL Server Connection

First, add a Connection from the Toolbox to your SQL Server / Azure SQL database

![image](https://user-images.githubusercontent.com/4169187/29608820-978c7f82-87f5-11e7-9052-9d72cd58eda0.png)

## Migrate via "one step" GUI

If you are migrating to SQLite or SQL Server Compact 4.0, you can choose to use the simple one-step GUI:

![image](https://user-images.githubusercontent.com/4169187/29609307-0d08a6fe-87f7-11e7-8939-ebf3c29d4c22.png)

## Migrate via script

If you prefer script or must migrate to SQL Server Compact 3.5, use the script base solution. 

From the SQL Server connection, choose "Script Database", then "Script Database Schema and Data". This will create a script file on your disk.

![image](https://user-images.githubusercontent.com/4169187/29608879-c1365718-87f5-11e7-9331-f966df92ec12.png)

Then connect to a new or existing SQL Compact or SQLite database file

![image](https://user-images.githubusercontent.com/4169187/29608936-edcdece6-87f5-11e7-984b-920d418ed67e.png)

![image](https://user-images.githubusercontent.com/4169187/29609154-9859f7f4-87f6-11e7-8b58-891f823a1644.png)

Open a New Query window

![image](https://user-images.githubusercontent.com/4169187/29608994-179d528c-87f6-11e7-85fa-c489c1dbb813.png)

In the query window, open the script generated above (first button highlighted below) , and then run it (second button highlighted below)

![image](https://user-images.githubusercontent.com/4169187/29609057-4734e4c4-87f6-11e7-9323-d9e058d941a1.png)

And you are done!