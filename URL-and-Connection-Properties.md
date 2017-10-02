# Cloud Spanner Connection Properties
The Google Cloud Spanner JDBC Driver supports the following connection properties and URL parts:
* Base URL: jdbc:cloudspanner://localhost (Required)
* Project: The project id on Google Cloud (Required; E.g. helpful-hall-123456)
* Instance: The instance id on Google Cloud Spanner (Required; E.g. test-instance)
* Database: The database name on Google Cloud Spanner (Required; E.g. test-db)
* PvtKeyPath: Path to a local key file for a service account with permission to access Cloud Spanner (Required when OAuthAccessToken is not set; E.g. C:\Users\MyUserName\cloudspanner-key.json)
* OAuthAccessToken: An OAuth access token for a session with access to Google Cloud Spanner (It is recommended to use PvtKeyPath instead of an OAuth access token)
* SimulateProductName: Use this property in order to get the Cloud Spanner driver to report a different product name than Google Cloud Spanner when the method DatabaseMetaData#getDatabaseProductName() is called. Some applications and frameworks use this method to determine how certain queries should be generated. If such a framework does not support Google Cloud Spanner, you can use this property into letting the framework think it is communicating with some other database. One known example where this is necessary, is when using Google Cloud Spanner in combination with Spring Batch and JPA.
* AllowExtendedMode: Set this property to **true** to allow larger bulk inserts/updates/deletes than normally allowed by Cloud Spanner. When this property is set, the driver will try to break large updates into several batches in order to circumvent the [known transaction quotas of Google Cloud Spanner](https://cloud.google.com/spanner/quotas). Large insert/update/delete statements will be executed in several batches, each batch being its own transaction separate from the running transaction on your current JDBC connection. This means that the statement will *NOT* be executed as one single transaction, but as a number of transactions, each of which could fail.
  
If AllowExtendedMode is not set (or set to false), the driver will never try to break up large updates into several batches. If you issue a statement that exceeds the transaction quotas of Cloud Spanner, Cloud Spanner will report an error and the transaction will be rolled back. You could still try to split your statement into several smaller updates and run these manually in different transactions.
  
## Example URL
`jdbc:cloudspanner://localhost;Project=adroit-valve-123456;Instance=test-instance;Database=test-db;PvtKeyPath=C:\Users\MyUserName\Documents\CloudSpannerKeys\cloudspanner-key.json;AllowExtendedMode=true`