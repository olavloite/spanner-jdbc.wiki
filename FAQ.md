# Frequently Asked Questions

**Does the driver support Data Manipulation Language statements (insert, update, delete)?**  
Yes, the driver does support these, although because of the underlying limits of Google Cloud Spanner, it only supports manipulation operations operating on one row at a time. In other words:
* INSERT statements must specify a single 'VALUES (...)' specification
* UPDATE and DELETE statements must specify a WHERE primary-key=:value clause. The primary-key could consist of multiple columns.
* In version 0.15 and newer, the driver also supports bulk INSERT operations:  
_INSERT INTO table_  
_(COL1, COL2, ...)_  
_SELECT COL1, COL2, ..._  
_FROM other_table_  
_WHERE COL3>? AND COL4=?_  
* In version 0.15 and newer, the driver also supports bulk UPDATE operations using the INSERT-syntax in combination with a ON DUPLICATE KEY UPDATE-clause:  
_INSERT INTO table_  
_(COL1, COL2, ...)_  
_SELECT COL1, COL2, ..._  
_FROM table_  
_WHERE COL3>? AND COL4=?_  
_ON DUPLICATE KEY UPDATE_  

**Does the driver support transactions?**  
No, the driver currently ignores transaction statements. Support for transactions is planned in future releases.


**Can I use the driver with tools like DBVisualizer?**  
Yes, the driver can be used with third-party tools to access a Google Cloud Spanner database. Because the underlying Google Cloud Spanner API is used by the driver, and this API does some dynamic service loading, the driver must be placed in the JRE/lib/ext directory of the JRE that is used by the third-party tool. Follow these steps to use the driver with DBVisualizer:
1. Download the driver **with dependencies** (https://github.com/olavloite/spanner-jdbc/releases) and place it in your JRE/lib/ext directory (this is necessary because of dynamic loading of services done by the underlying Google Cloudspanner API). Make sure you place it in the lib/ext directory of the JRE you are actually using with DBVisualizer.
1. Open DBVisualizer and open Driver Manager. Click on Create a new Driver.
1. Give it the name Cloudspanner
1. URL format is jdbc:cloudspanner://localhost;Project=projectId;Instance=instanceId;Database=databaseName;PvtKeyPath=key_file
1. Driver class is automatically selected.
1. Close the Driver Manager and make a new connection using the new driver.
