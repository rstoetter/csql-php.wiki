Method SqlDateTime2DateTime( )  - of API Reference dev
-----
```
 public  static   \rstoetter\cSQL\DateTime|null rstoetter\cSQL\cSQL::SqlDateTime2DateTime(string|null $sql_datetime)
```
* Namespace : rstoetter\cSQL
* Class name: [cSQL](dev-rstoetter-cSQL-cSQL)
* This method is defined by the class rstoetter\cSQL\cSQL

The method SqlDateTime2DateTime( ) returns a DateTime object, if $sql_datetime is a valid SQL datetime string or NULL, if $sql_datetime is a zero SQL datetimetime string (&#039;0000-00-00 00:00:00&#039;) or an empty string or is null

Example:



#### Arguments
* $sql_datetime **string|null** - &lt;p&gt;is the value to test&lt;/p&gt;


#### Returns
    \rstoetter\cSQL\DateTime|null a DateTime object according to the settings in $sql_datetime or null, if $sql_datetime is a zero SQL datetime




