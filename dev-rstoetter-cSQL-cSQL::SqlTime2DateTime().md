Method SqlTime2DateTime( )  - of API Reference dev
-----
```
 public  static   \rstoetter\cSQL\DateTime|null rstoetter\cSQL\cSQL::SqlTime2DateTime(string|null $sql_time)
```
* Namespace : rstoetter\cSQL
* Class name: [cSQL](dev-rstoetter-cSQL-cSQL)
* This method is defined by the class rstoetter\cSQL\cSQL

The method SqlDate2DateTime( ) returns a DateTime object, if $sql_time is a valid SQL time string or NULL, if $sql_time is a zero SQL time string (&#039;00:00:00&#039;) or an empty string or is null

Example:



#### Arguments
* $sql_time **string|null** - &lt;p&gt;is the value to test&lt;/p&gt;


#### Returns
    \rstoetter\cSQL\DateTime|null a DateTime object according to the settings in $sql_time or null, if $sql_time is a zero SQL time




