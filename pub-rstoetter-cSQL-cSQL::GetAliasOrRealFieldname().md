Method GetAliasOrRealFieldname( )  - of API Reference pub
-----
```
 public  static   string rstoetter\cSQL\cSQL::GetAliasOrRealFieldname(string $field_name, string $table_definition)
```
* Namespace : rstoetter\cSQL
* Class name: [cSQL](pub-rstoetter-cSQL-cSQL)
* This method is defined by the class rstoetter\cSQL\cSQL

The method GetAliasOrRealFieldname( ) returns the real field name or the alias with the table and schema name - if mentioned.

$field_name must not contain joins
functions will be removed from the field name

Example:



#### Arguments
* $field_name **string** - &lt;p&gt;the field name to analyze&lt;/p&gt;
* $table_definition **string** - &lt;p&gt;the table definition as meant in a select statement ( ie: &quot;table1, table2 as t2&quot; )&lt;/p&gt;


#### Returns
    string the real field name or the alias




