# DDL Statements
Data Definition Language statements (CREATE TABLE, CREATE INDEX, ALTER TABLE, DROP TABLE,...) can be issued using this driver. The syntax follows the normal syntax of Google Cloud Spanner. The reference documentation can be found here: [https://cloud.google.com/spanner/docs/data-definition-language](https://cloud.google.com/spanner/docs/data-definition-language)

DDL statements are quite slow on Google Cloud Spanner. The JDBC driver therefore contains a number of tricks and special commands to make it easier to deal with this.

## Asynchronous Execution
DDL statements can be sent to Google Cloud Spanner for execution in the background, releasing the connection for other statements while the DDL operation runs in the background. Use the connection property `AsyncDdlOperations` to enable/disable asynchronous execution of DDL statements. The property can be set during the creation of the connection (as a property or a part of the URL), or it can be changed dynamically using a SET_CONNECTION_PROPERTY statement. Issuing the following statements enables, disables and resets the async mode (resetting means setting the value equal to the initial value for the connection):

```SQL
SET_CONNECTION_PROPERTY AsyncDdlOperations=true;
SET_CONNECTION_PROPERTY AsyncDdlOperations=false;
RESET_CONNECTION_PROPERTY AsyncDdlOperations;
```

Enabling and disabling the property dynamically allows you to include it in scripts containing several DDL-statements like this:

```SQL
SET_CONNECTION_PROPERTY AsyncDdlOperations=true;

drop table test1;
drop table test2;
drop table test3;

create table test1 (id int64 not null, name string(100)) primary key (id);
create table test2 (id int64 not null, name string(100)) primary key (id);
create table test3 (id int64 not null, name string(100)) primary key (id);

RESET_CONNECTION_PROPERTY AsyncDdlOperations;
```
