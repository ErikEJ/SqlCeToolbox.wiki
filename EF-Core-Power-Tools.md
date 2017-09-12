Preview of useful design-time DbContext features, added to the Visual Studio Solution Explorer context menu.

You can download the daily build from [VSIX Gallery](http://vsixgallery.com/extensions/f4c4712c-ceae-4803-8e52-0e2049d5de9f/extension.vsix)
      
## Reverse Engineer - Generate POCO classes, derived DbContext and mapping for an existing database.

EF Core allows you to use the `Scaffold-DbContext` or the `dotnet ef dbcontext scaffold` commands to reverse engineer a database and create entity and DbContext classes for your database tables.

This approach has a number of disadvantages, however:
- You must add design time components to your project, that you can easily end up deploying to production, thus increasing your app footprint (size) for no reason
- It is not easy to specify which tables to scaffold, and there is no easy way to generate only entity (POCO) or DbContext classes.

### Reverse Engineer - workflow

Right click a project in Solution Explorer, select "EF Core Power Tools" - "Reverse Engineer" (if the menu does not appear, please let me know your project type)

Connect to a SQL Server or SQLite database (SQL Compact coming soon).

In order to use SQLite, install the SQLite ADO.NET provider as described [here](https://github.com/ErikEJ/SqlCeToolbox/wiki/EF6-workflow-with-SQLite-DDEX-provider#install-sqlite-in-gac)

In order to use SQL Server Compact 4.0, install [the 4.0 SP1 runtime](http://www.microsoft.com/en-us/download/details.aspx?id=30709)

![](https://github.com/ErikEJ/SqlCeToolbox/blob/master/img/efcreveng1.png)

Then you can choose which tables to include in your model, and you can save or load the list of tables from a text file.

![](https://github.com/ErikEJ/SqlCeToolbox/blob/master/img/efcreveng2.png)

In the second dialog, you can choose 

* the name of the DbContext class
* the namespace to be used
* optional subfolder path in the project (for example Model)
* whether to generate both DbContext and entity (POCO) classes
* to use DataAnnotations rather than the fluent API (as much as possible)
* use table and column names from the database
* optionally add the relevant EF Core packages to the project

Click OK, and C# code with the desired options will be generated in the current project

## View DbContext Model as Graph

Right click a .cs file containing a derived DbContext, and select "EF Core Power Tools" - "View DbContext Model as Graph" to generate a graphical representation of your model. 

If you get errors using this feature, I provide an alternate approach: You can install the NuGet package [ErikEJ.EntityFrameworkCore.DgmlBuilder](https://www.nuget.org/packages/ErikEJ.EntityFrameworkCore.DgmlBuilder/) (currently in pre release), and add code like this to create the diagram:

````csharp
    using (var myContext = new MyDbContext())
    {
        var dgml = myContext.AsDgml();
        var path = Path.GetTempFileName() + ".dgml";
        File.WriteAllText(path, dgml, Encoding.UTF8);
        Process.Start(path);
    }
````

## View DbContext Model as Text

Right click a .cs file containing a derived DbContext, and select "EF Core Power Tools" - "View Model as Text" to generate a textual representation of your model as described in the [blog post from Arthur Vickers](https://blog.oneunicorn.com/2016/11/17/ef-core-1-1-looking-at-your-model-in-the-debug) 

