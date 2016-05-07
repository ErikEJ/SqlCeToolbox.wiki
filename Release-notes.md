# Release 4.6 (planned)

**New features**

* Now with Graphical Query Plan directly in the product, no longer need to launch SSMS or similar. (Using: https://github.com/Giorgi/LINQPad.QueryPlanVisualizer )
* Enable support for Dev15 (next version of Visual Studio)

**Fixes and improvements**

* Minimized VS UI blocking on launch, by getting the list of databases in the background
* Only show SQLite data types in Table Builder
* Improved About dialog with 150% font size
* Improved Visual Studio version check
* Clarify that the DDEX providers do not support the Data Source Configuration Wizard

**Bug fixes**

* Connection dialog should not close on error when clicking OK
* Enable SQLite datetime editing in "Edit Table Data" to be optional
* Forcing DDEX registration for the SQLCE 3.5 provider did not work
* Scroll bars were always visible in Query editor

