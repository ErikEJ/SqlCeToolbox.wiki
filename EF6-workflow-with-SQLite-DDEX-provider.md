The System.Data.SQLite provider does not support Visual Studio 2017. This post describes how to work with SQLite and Entity Framwork 6 using the "SQLite Toolbox" DDEX provider for EF6.

* Install Toolbox
* Install SQLite in GAC
* Install SQLite EF provider in project
* Run EDM Wizard

**1. Install latest Toolbox**

Once per Visual Studio edition (daily build at https://github.com/ErikEJ/SqlCeToolbox/wiki/Release-notes )
 
**2. Install SQLite in GAC**

Once per machine. Download sqlite-netFx46-setup-bundle-x86-2015-1.0.105.2.exe (from https://system.data.sqlite.org/index.html/doc/trunk/www/downloads.wiki)
 
Select "Full Installation"

Select: Install the assemblies into the global assembly cache" (VS Designer components not required)

![sqliteddex2](https://cloud.githubusercontent.com/assets/4169187/26527607/9d7ecd16-4397-11e7-90f2-0fd77c3e3afc.png)

**Restart Visual Studio**

Verify that the EF6 provider is installed in GAC from the Toolbox "About" dialog:

![sqliteddex2](https://cloud.githubusercontent.com/assets/4169187/26527607/9d7ecd16-4397-11e7-90f2-0fd77c3e3afc.png)

![sqliteddex](https://user-images.githubusercontent.com/4169187/27509099-19692314-58f5-11e7-8337-20fd50038bc9.png)

**3. Install System.Data.Sqlite NuGet package**

Install in each project. Make sure to install the same version as the tools package above! Build project. Packages.config should look like this:

```
<?xml version="1.0" encoding="utf-8"?>
<packages>
  <package id="EntityFramework" version="6.1.3" targetFramework="net461" />
  <package id="System.Data.SQLite" version="1.0.105.2" targetFramework="net461" />
  <package id="System.Data.SQLite.Core" version="1.0.105.2" targetFramework="net461" />
  <package id="System.Data.SQLite.EF6" version="1.0.105.2" targetFramework="net461" />
  <package id="System.Data.SQLite.Linq" version="1.0.105.2" targetFramework="net461" />
</packages>
```

App.config should look like this:

```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <configSections>
    <section name="entityFramework" type="System.Data.Entity.Internal.ConfigFile.EntityFrameworkSection, EntityFramework, Version=6.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" requirePermission="false" />
  </configSections>
  <entityFramework>
    <providers>
      <provider invariantName="System.Data.SQLite.EF6" type="System.Data.SQLite.EF6.SQLiteProviderServices, System.Data.SQLite.EF6" />
    </providers>
  </entityFramework>
  <system.data>
    <DbProviderFactories>
      <remove invariant="System.Data.SQLite.EF6" />
      <add name="SQLite Data Provider (Entity Framework 6)" invariant="System.Data.SQLite.EF6" description=".NET Framework Data Provider for SQLite (Entity Framework 6)" type="System.Data.SQLite.EF6.SQLiteProviderFactory, System.Data.SQLite.EF6" />
    <remove invariant="System.Data.SQLite" />
   </DbProviderFactories>
  </system.data>
</configuration>
```

**4. Run Entity Data Model Wizard**

Add, New Item, Data, ADO.NET Entity Data Model. Choose "EF Designer from Database" or "Code First from Database"

Use "SQLite Provider (Simple for EF6 by ErikEJ)" when creating a connection to your SQLite database file.

![sqliteddex3](https://cloud.githubusercontent.com/assets/4169187/26527631/f2e04384-4397-11e7-8bef-d69743a4c222.png)

