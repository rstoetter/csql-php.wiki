Method RemoveQualification( )  - of API Reference pub
-----
```
 public  static   string rstoetter\cSQL\cSQL::RemoveQualification(string $org_field_name, boolean $remove_alias)
```
* Namespace : rstoetter\cSQL
* Class name: [cSQL](pub-rstoetter-cSQL-cSQL)
* This method is defined by the class rstoetter\cSQL\cSQL

The method RemoveQualification( ) removes schema name and table name from the fully qualified field name $org_field_name.

Functions get lost in this process


Example:



#### Arguments
* $org_field_name **string** - &lt;p&gt;the qualified field name&lt;/p&gt;
* $remove_alias **boolean** - &lt;p&gt;if $remove_alias is true, then the alias will be removed, too. Defaults to true.&lt;/p&gt;


#### Returns
    string $org_field_name without schema name and table name.




