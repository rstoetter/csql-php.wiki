Method SqlDate2DateTime( )  - of API Reference pub
-----
```
 public  static   \rstoetter\cSQL\DateTime|null rstoetter\cSQL\cSQL::SqlDate2DateTime(string|null $sql_date)
```
* Namespace : rstoetter\cSQL
* Class name: [cSQL](pub-rstoetter-cSQL-cSQL)
* This method is defined by the class rstoetter\cSQL\cSQL

The method SqlDate2DateTime( ) returns a DateTime object, if $sql_date is a valid SQL date string or NULL, if $sql_date is a zero SQL date string (&#039;0000-00-00&#039;) or an empty string or is null

Example:



#### Arguments
* $sql_date **string|null** - &lt;p&gt;is the value to test&lt;/p&gt;


#### Returns
    \rstoetter\cSQL\DateTime|null a DateTime object according to the settings in $sql_date or null, if $sql_date is a zero SQL date




