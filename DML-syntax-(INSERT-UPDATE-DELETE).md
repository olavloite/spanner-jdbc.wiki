# Data Manipulation Language syntax

Google Cloud Spanner does not natively support DML statements (INSERT, UPDATE, DELETE). The JDBC driver therefore defines its own syntax for DML statements. Because of the limitations of the underlying Cloudspanner API, the actual updating is limited to updating single rows. The driver is however able to analyze SQL-statements and convert these into a bulk of updates on single rows. This is done by specifying a SELECT-statement as part of the INSERT- or UPDATE-statement. This SELECT-statement is used by the driver to obtain a resultset with the values that should be used for the update, and are sent back to Google Cloud Spanner as INSERT/UPDATE-statements.

### INSERT
    INSERT INTO _table_name_ (_column_specifications_)  
    VALUES  
    (_value_specifications_)  

### BULK INSERT
    INSERT INTO _table_name_ (_column_specifications_)  
    SELECT _value_specifications_  
    FROM _table_name_  
    WHERE _where_clause_  
  
  
### UPDATE
    UPDATE _table_name_ SET  
    _column_name_ = _value_specification_ [, _column_name_ = _value_specification_ ...]  
    WHERE _primary_key_column_ = _value_specification_ [AND _primary_key_column_ = _value_specification_]  

### BULK UPDATE
    UPDATE _table_name_ SET  
    _column_name_ = _value_specification_ [, _column_name_ = _value_specification_ ...]  
    WHERE _where_clause_  
  
  Alternative insert-or-update:  

    INSERT INTO _table_name_ (_column_specifications_)  
    SELECT _value_specifications_  
    FROM _table_name_  
    WHERE _where_clause_  
    ON DUPLICATE KEY UPDATE  
  
  
### DELETE
    DELETE FROM _table_name_  
    WHERE _primary_key_column_ = _value_specification_ [AND _primary_key_column_ = _value_specification_]  
  
### BULK DELETE
    DELETE FROM _table_name_  
    WHERE _where_clause_

  
### VALUE_SPECIFICATION
Values can be specified as normal SQL literals, with a couple of exceptions:  
You can use the specifications of Google Cloud Spanner: [https://cloud.google.com/spanner/docs/functions-and-operators#casting](https://cloud.google.com/spanner/docs/functions-and-operators#casting)  
Examples:
* DATE: CAST('2017-10-01' AS DATE)
* TIMESTAMP: CAST('2017-10-01 10:00:00 Europe/Amsterdam' AS TIMESTAMP)


Or you can use the expressions supported by the SQL Parser:
* BYTES should be specified in hex format: _0x00aa11bb_
* DATE: _{d 'yyyy-mm-dd'}_
* TIMESTAMP: _{ts 'yyyy-mm-dd hh:mm:ss.f . . .'}_ (second fractions are optional)
* TIME: _{t 'yyyy-mm-dd hh:mm:ss.f . . .'}_ (second fractions are optional)
