Method CombineFieldName( )  - of API Reference pub
-----
```
 public  static   string rstoetter\cSQL\cSQL::CombineFieldName(string $schema_name, string $table_name, string $field_name)
```
* Namespace : rstoetter\cSQL
* Class name: [cSQL](pub-rstoetter-cSQL-cSQL)
* This method is defined by the class rstoetter\cSQL\cSQL

The method CombineFieldName( ) constructs a fully qualified field name out of schema, table and column name  surrounded by ( and ) and a select statement )

If $field_name is surrounded by functions then the functions will be applied on the fully qualified field name
$schema_name, $table_name and $field_name must not be empty strings.

Example:



#### Arguments
* $schema_name **string** - &lt;p&gt;the name of the schema&lt;/p&gt;
* $table_name **string** - &lt;p&gt;the name of the table&lt;/p&gt;
* $field_name **string** - &lt;p&gt;the field name&lt;/p&gt;


#### Returns
    string a fully qualified field name out of schema, table and column name  surrounded by ( and ) and a select statement )




