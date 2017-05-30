EF Core allows you to use the `Scaffold-DbContext` or the `dotnet ef dbcontext scaffold` commands to reverse engineer a database and create entity and DbContext classes for your database tables.

This approach has a number of disadvantages, however:
- You must add design time components to your project, that you can easily end up deplying to production, thus increasing your app footprint (size) for no reason
- It is not easy to specify which tables to scaffold, and there is no easy way to generate only entity (POCO) or DbContext classes.

"SQLite Toolbox" offers a simple UI, that solves these issues in a simple manner.

Simply connect to a SQL Server, SQLite or SQL Server Compact database in the Toolbox, right click and select "Generate Code", "Add EF Core Model to current project"

![](https://github.com/ErikEJ/SqlCeToolbox/blob/master/img/efcreveng1.png)

In the first dialog, you can choose which tables to include in your model, and you can save or load the list of tables from a text file.

![](https://github.com/ErikEJ/SqlCeToolbox/blob/master/img/efcreveng2.png)

In the second dialog, you can choose 

* the name of the DbContext class
* the namespace to be used
* optional subfolder path in the project (for example Model)
* whether to generate both DbContext and entity (POCO) classes
* to use DataAnnotations rather than the fluent API (as much as possible)
* optionally add the relevant EF Core packages to the project

Click OK, and C# code with the desired options will be generated in the current project

[See a small video demonstrating the workflow](https://twitter.com/ErikEJ/status/834405829889638402)
