# How do I get started using the Toolbox?
Congratulations, you have now installed the extension. 
To start using it in Visual Studio, launch the Toolbox from the button in Server Explorer, or from the Tools menu (View menu in SSMS):

![](https://github.com/ErikEJ/SqlCeToolbox/blob/master/img/toolbox4.png)

If you like this free tool, I would be very grateful for a [review](https://visualstudiogallery.msdn.microsoft.com/0e313dfd-be80-4afb-b5e9-6e74d369f7a1/view/Reviews)

You can always get in touch with me on [Twitter - @ErikEJ](http://twitter.com/ErikEJ)

[Get an overview of my tools and utilities for embedded database development](http://erikej.github.io/SqlCeToolbox/)

The Toolbox requires one (or both) of these SQL Server Compact runtime MSIs to be installed, if you want to connect to a SQL Server Compact database file:

[Download 3.5 SP2](http://www.microsoft.com/en-us/download/details.aspx?id=5783)

[Download 4.0 SP1](http://www.microsoft.com/en-us/download/details.aspx?id=30709)

# How do I use the SQL Server Compact & SQLite Toolbox

If you would like more information about using the Toolbox, you can [watch a 32 minute demo video (version 4, mainly SQLite)](http://channel9.msdn.com/Shows/Visual-Studio-Toolbox/SQL-Server-Compact-and-SQLite-Toolbox) or [watch a 25 minute demo video (version 2.6 (SQL Compact)](http://channel9.msdn.com/Shows/Visual-Studio-Toolbox/Visual-Studio-Toolbox-SQL-Server-Compact-Toolbox) on Channel 9, or you can download an overview e-book [Building Standalone Data-Driven Applications using SQL Server Compact 4.0](http://www.c-sharpcorner.com/ebooks/free/54/building-standalone-data-driven-applications-using-sql-serve.aspx). I also have a number of [feature blog posts](http://erikej.blogspot.dk/2010/07/content-overview.html) available.

I have three wiki posts on Entity Framework code generation with help from the Toolbox:
- [EF6 workflow with SQLite DDEX provider](https://github.com/ErikEJ/SqlCeToolbox/wiki/EF6-workflow-with-SQLite-DDEX-provider)
- [Entity Framework Core Database First (Reverse Engineering) with EF Core Power Tools](https://github.com/ErikEJ/EFCorePowerTools/wiki/Reverse-Engineering)
- [EntityFramework Reverse POCO Code First Generator](https://github.com/ErikEJ/SqlCeToolbox/wiki/EntityFramework-Reverse-POCO-Code-First-Generator)

![](https://github.com/ErikEJ/SqlCeToolbox/blob/master/img/VSToolbox2_1.png)
[Demo video on Channel 9 (version 4.0)](http://channel9.msdn.com/Shows/Visual-Studio-Toolbox/SQL-Server-Compact-and-SQLite-Toolbox)

![](https://github.com/ErikEJ/SqlCeToolbox/blob/master/img/vstoolboxvidsmall.png)
[Demo video on Channel 9 (version 2.6)](http://channel9.msdn.com/Shows/Visual-Studio-Toolbox/Visual-Studio-Toolbox-SQL-Server-Compact-Toolbox)

# How do I contribute

If you encounter a bug or have a feature request, please use the [Issue Tracker](https://github.com/ErikEJ/SqlCeToolbox/issues/new)

The Toolbox is open source and welcomes any contribution. There are a number of issues in the [Backlog](https://github.com/ErikEJ/SqlCeToolbox/issues?q=is%3Aissue+milestone%3ABacklog+is%3Aclosed) that the project needs help with!

# Building and debugging

In order to build the source code, use Visual Studio 2017 - run as Administrator. You will also need the SQL Server Compact 3.5 SP2 and 4.0 runtimes installed. To debug, make VSToolbox the startup project, and ensure your build configuration is Debug, x86 (not AnyCPU). 

To debug the SSMS extension: Same as above - make SSMSToolbox the startup project. In project properties, Debug, select "Start external program": **C:\Program Files (x86)\Microsoft SQL Server\140\Tools\Binn\ManagementStudio\Ssms.exe** In project properties, VSIX, make sure a three checkboxes are checked, and use this path for location: **C:\Program Files (x86)\Microsoft SQL Server\140\Tools\Binn\ManagementStudio\Extensions\SqlCeToolbox**



