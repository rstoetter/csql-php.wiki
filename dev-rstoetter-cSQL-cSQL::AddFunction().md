Method AddFunction( )  - of API Reference dev
-----
```
 public  static   mixed rstoetter\cSQL\cSQL::AddFunction(string $column_name, string $function_pre, string $function_post)
```
* Namespace : rstoetter\cSQL
* Class name: [cSQL](dev-rstoetter-cSQL-cSQL)
* This method is defined by the class rstoetter\cSQL\cSQL

The method AddFunction( ) adds a function to an expression part with a column name

Example:

cSQL::AddFunction( &#039;id_account as ia&#039;, &#039;TRIM( &#039; , &#039; )&#039; );



#### Arguments
* $column_name **string** - &lt;p&gt;the name of the column, which can have an alias, too&lt;/p&gt;
* $function_pre **string** - &lt;p&gt;holds the left part of the function&lt;/p&gt;
* $function_post **string** - &lt;p&gt;holds the right trailing part of the function&lt;/p&gt;





