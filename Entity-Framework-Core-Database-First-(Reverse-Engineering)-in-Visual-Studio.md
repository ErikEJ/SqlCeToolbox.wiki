EF Core allows you to use the `Scaffold-DbContext` or the `dotnet ef dbcontext scaffold` commands to reverse engineer a database and create entity and DbContext classes for your database tables.

This approach has a number of disadvantages, however:
- You must add design time components to your project, that you can easily end up deplying to production, thus increasing your app footprint (size) for no reason
- It is not easy to specify which tables to scaffold, and there is no easy way to only generate only entity or DbContext classes.

"SQLite Toolbox" offers a simple UI, that solves these issues in a simple manner.

Simply connect to a SQL Server, SQLite or SQL Server Compact database in the Toolbox, right click and select "Generate Code", "Add EF Core Model to current project"




