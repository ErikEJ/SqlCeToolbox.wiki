**Beautifully generated Entity Framework 'Code First' code**

Reverse engineers an existing SQL Server Compact database and generates Entity Framework Code First POCO classes, Configuration mappings and DbContext. Includes support for WCF.

* Downloadable VSIX installer from the [visual studio gallery](https://visualstudiogallery.msdn.microsoft.com/ee4fcff9-0c4c-4179-afd9-7a2fb90f5838).
* Watch the in-depth course at [pluralsight](https://app.pluralsight.com/library/courses/code-first-entity-framework-legacy-databases/table-of-contents) ![logo](http://www.simonhughes.co.uk/pluralsight-logo-tiny.png) This covers everything the generator can do, and show you step-by-step how to reverse engineer your database properly.

### To install and use the generator:

* For Visual Studio 2012 & 2013, install Entity Framework 6.x Tools
  [available here](http://www.microsoft.com/en-us/download/details.aspx?id=40762)
  This installs the required EF6.Utility.CS.ttinclude which is used for pluralisation
  You only need to do this once.
* Use Nuget and install EntityFramework.SqlServerCompact 
* Add a connect string to your app.config. Something like:
```xml
<connectionStrings>
  <add name="MyDbContext"
       providerName="System.Data.SqlServerCe.4.0"
       connectionString="Data Source=C:\data\Northwind.sdf" />
</connectionStrings>
```
* In Visual Studio, right click project and select "add - new item".
* Select Online, and search for **reverse poco** (if you have not installed the template already).
* Select **EntityFramework Reverse POCO Generator**.
* Give the file a name, such as `Database.tt` and click Add.
* Edit the `Database.tt` file and specify the connection string as "**MyDbContext**" which matches your name in `app.config`.
* Save the `Database.tt` file, which will now generate the `Database.cs` file.
* There are many options you can use to customise the generated code.
  All of these settings are in the `Database.tt` files.

### What's new

[Click here](https://github.com/sjh37/efreversepoco/wiki/What's-New) to see what's new in the latest release.

### Highly customisable output

This generator was designed to be customisable from the very beginning, and not fixed and rigid like other generators.
Go and play with the settings in the `<database>.tt` file, that's what it's there for.

If your database changes, simply re-save the `<database>.tt` file. It's that simple.

[Click here](https://github.com/sjh37/efreversepoco/wiki/Full-control-over-the-generated-code) to see a full list of features.

