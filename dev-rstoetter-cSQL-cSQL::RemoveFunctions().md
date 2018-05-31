Method RemoveFunctions( )  - of API Reference dev
-----
```
 public  static   string rstoetter\cSQL\cSQL::RemoveFunctions(string $expression)
```
* Namespace : rstoetter\cSQL
* Class name: [cSQL](dev-rstoetter-cSQL-cSQL)
* This method is defined by the class rstoetter\cSQL\cSQL

The method RemoveFunctions( ) removes all functions from the query string $expression. It strips any functions surrounding a column name and saves the alias, if any

Example:



#### Arguments
* $expression **string** - &lt;p&gt;the query string&lt;/p&gt;


#### Returns
    string the query string without the function calls




