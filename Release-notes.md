# Release 4.6 (planned)

**New features**
* New code generation option for SQL Server Compact: Entity Framework Code First from Database (using https://github.com/sjh37/EntityFramework-Reverse-POCO-Code-First-Generator )
* Entity Framework Code First from DacPac, the output from a SQL Server Data Tool Database Project. Only for SQL Server
* Graphical Query Plan directly in the product, no longer need to launch SSMS or similar. (Using: https://github.com/Giorgi/LINQPad.QueryPlanVisualizer )
* Enable support for Dev 15 (next version of Visual Studio)

**Improvements**

* Minimized VS UI blocking on launch, by getting the list of databases in the background
* Only show SQLite data types in Table Builder
* Improved About dialog with 150% font size
* Improved Visual Studio version check
* Clarify that the DDEX providers do not support the Data Source Configuration Wizard
* Made simple result grid the default, and made result font slightly smaller
* Improved visibility of Column Search dialog in Edit grid

**Bug fixes**

* Connection dialog should not close on error when clicking OK
* Enable SQLite datetime editing in "Edit Table Data" to be optional
* Forcing DDEX registration for the SQLCE 3.5 provider did not work
* Scroll bars were always visible in Query editor
* Crash caused by broken SQL Compact 3.5 SP1 installation prevented by requiring version 3.5 SP2 in order for SQL Compact 3.5 support to be available
* Fix for OOM exception with large files in SQL Editor (thanks https://github.com/AlexL70 )
* Fix SQLite date default (was missing a space after "current_timestamp" )
