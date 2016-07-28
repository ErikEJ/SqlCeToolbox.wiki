**Issue**

Menu options are grayed out (unavailable)

**Solution**

The Toolbox requires one of these SQL Server Compact runtime MSIs to be installed, if you want to connect to a SQL Server Compact database file:

[Download 3.5 SP2](http://www.microsoft.com/en-us/download/details.aspx?id=5783) - installed with VS 2010

[Download 4.0 SP1](http://www.microsoft.com/en-us/download/details.aspx?id=30709) - installed with VS 2012
(No runtimes are installed with VS 2013 and later)

**Issue**

You get this error message:

![](https://github.com/ErikEJ/SqlCeToolbox/blob/master/img/toolboxerror.png)

(The Toolbox depends on this)

**Solution**

Reinstall/Repair your SQL Server Compact 3.5 SP2 installation. Download link above.

**Issue**

You cannot add a 4.0 connection:

![](https://github.com/ErikEJ/SqlCeToolbox/blob/master/img/VS10_SQLCE_toolbx.jpg)

**Solution**

Check your About screen (Question mark icon) - the SQL Server Compact 4.0 runtime MSI must be installed. Download link above.

**Issue**

The given key was not present in the dictionary 

**Solution**

(http://hestia.typepad.com/flatlander/2010/08/fixing-the-server-explorer-the-given-key-was-not-present-in-the-dictionary-error.html)

**Issue**

CSV import produces garbled international characters 

**Solution**

Make sure the .csv file is saved in UTF-8 format

**Issue**

SSMS error message: Unsaved documents cannot be cut or copied to the clipboard from the Miscellaneous Files project 

**Solution**

https://documentation.red-gate.com/display/SS1/Unsaved+documents+cannot+be+cut+or+copied+to+the+clipboard+from+the+Miscellaneous+Files+project 
