# Data Manipulation Language syntax

Google Cloud Spanner does not natively support DML statements (INSERT, UPDATE, DELETE). The JDBC driver therefore defines its own syntax for DML statements. Because of the limitations of the underlying Cloudspanner API, the DML syntax is limited to statements operating on one record at a time.

### INSERT
INSERT INTO _table_name_ (_column_specifications_)  
VALUES  
(_value_specifications_)  
  
  
### UPDATE
UPDATE _table_name_ SET  
_column_name_ = _value_specification_ [, _column_name_ = _value_specification_ ...]  
WHERE _primary_key_column_ = _value_specification_ [AND _primary_key_column_ = _value_specification_]  


### DELETE
DELETE FROM _table_name_  
WHERE _primary_key_column_ = _value_specification_ [AND _primary_key_column_ = _value_specification_]  
  
  
### VALUE_SPECIFICATION
Values can be specified as normal SQL literals, with a couple of exceptions:
* BYTES should be specified in hex format: _0x00aa11bb_
* DATE: _{d 'yyyy-mm-dd'}_
* TIMESTAMP: _{ts 'yyyy-mm-dd hh:mm:ss.f . . .'}_ (second fractions are optional)
* TIME: _{t 'yyyy-mm-dd hh:mm:ss.f . . .'}_ (second fractions are optional)
