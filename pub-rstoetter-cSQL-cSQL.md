rstoetter\cSQL\cSQL - of API Reference pub
-------


* Class name: cSQL
* Namespace: rstoetter\cSQL







## constants of class cSQL
----------


## properties of class cSQL
----------


*   static  public [cSQL::$m_id_extra](pub-rstoetter-cSQL-cSQL%3A%3A%24m_id_extra)
*   static  public [cSQL::$m_id_start_extra](pub-rstoetter-cSQL-cSQL%3A%3A%24m_id_start_extra)

## methods of class cSQL
-------

* [cSQL::AddFunction()](pub-rstoetter-cSQL-cSQL%3A%3AAddFunction())
```
      public  static  mixed rstoetter\cSQL\cSQL::AddFunction(string $column_name, string $function_pre, string $function_post)
```
* [cSQL::CheckedFieldName()](pub-rstoetter-cSQL-cSQL%3A%3ACheckedFieldName())
```
      public  static  mixed rstoetter\cSQL\cSQL::CheckedFieldName(\rstoetter\cSQL\string $field_name, \rstoetter\cSQL\bool $allow_subquery, \rstoetter\cSQL\bool $allow_function)
```
* [cSQL::CombineFieldName()](pub-rstoetter-cSQL-cSQL%3A%3ACombineFieldName())
```
      public  static  string rstoetter\cSQL\cSQL::CombineFieldName(string $schema_name, string $table_name, string $field_name)
```
* [cSQL::DotCount()](pub-rstoetter-cSQL-cSQL%3A%3ADotCount())
```
      public  static  integer rstoetter\cSQL\cSQL::DotCount(string $str)
```
* [cSQL::FieldNameIn()](pub-rstoetter-cSQL-cSQL%3A%3AFieldNameIn())
```
      public  static  string rstoetter\cSQL\cSQL::FieldNameIn(string $field_name_qualified)
```
* [cSQL::FormatStatement()](pub-rstoetter-cSQL-cSQL%3A%3AFormatStatement())
```
      public  static  string rstoetter\cSQL\cSQL::FormatStatement(string $sql)
```
* [cSQL::GetAliasFromTablename()](pub-rstoetter-cSQL-cSQL%3A%3AGetAliasFromTablename())
```
      public  static  string rstoetter\cSQL\cSQL::GetAliasFromTablename(string $table_name)
```
* [cSQL::GetAliasOrRealFieldname()](pub-rstoetter-cSQL-cSQL%3A%3AGetAliasOrRealFieldname())
```
      public  static  string rstoetter\cSQL\cSQL::GetAliasOrRealFieldname(string $field_name, string $table_definition)
```
* [cSQL::GetRealFieldname()](pub-rstoetter-cSQL-cSQL%3A%3AGetRealFieldname())
```
      public  static  string rstoetter\cSQL\cSQL::GetRealFieldname(string $field_name, string $table_definition)
```
* [cSQL::HasAlias()](pub-rstoetter-cSQL-cSQL%3A%3AHasAlias())
```
      public  static  boolean rstoetter\cSQL\cSQL::HasAlias(string $column_name)
```
* [cSQL::IsEscaped()](pub-rstoetter-cSQL-cSQL%3A%3AIsEscaped())
```
      public  static  boolean rstoetter\cSQL\cSQL::IsEscaped(string $name)
```
* [cSQL::IsExtraStartIdentifier()](pub-rstoetter-cSQL-cSQL%3A%3AIsExtraStartIdentifier())
```
      public  static  boolean rstoetter\cSQL\cSQL::IsExtraStartIdentifier(string $chr)
```
* [cSQL::IsFunctionSQL()](pub-rstoetter-cSQL-cSQL%3A%3AIsFunctionSQL())
```
      public  static  mixed rstoetter\cSQL\cSQL::IsFunctionSQL(\rstoetter\cSQL\string $sql)
```
* [cSQL::IsJoin()](pub-rstoetter-cSQL-cSQL%3A%3AIsJoin())
```
      public  static  boolean rstoetter\cSQL\cSQL::IsJoin(string $table_name)
```
* [cSQL::IsQualified()](pub-rstoetter-cSQL-cSQL%3A%3AIsQualified())
```
      public  static  boolean rstoetter\cSQL\cSQL::IsQualified(string $field_name)
```
* [cSQL::IsSqlZeroDate()](pub-rstoetter-cSQL-cSQL%3A%3AIsSqlZeroDate())
```
      public  static  boolean rstoetter\cSQL\cSQL::IsSqlZeroDate(string|null $sql_date)
```
* [cSQL::IsSqlZeroDateTime()](pub-rstoetter-cSQL-cSQL%3A%3AIsSqlZeroDateTime())
```
      public  static  boolean rstoetter\cSQL\cSQL::IsSqlZeroDateTime(string|null $sql_datetime)
```
* [cSQL::IsSqlZeroTime()](pub-rstoetter-cSQL-cSQL%3A%3AIsSqlZeroTime())
```
      public  static  boolean rstoetter\cSQL\cSQL::IsSqlZeroTime(string|null $sql_time)
```
* [cSQL::IsSubquerySQL()](pub-rstoetter-cSQL-cSQL%3A%3AIsSubquerySQL())
```
      public  static  boolean rstoetter\cSQL\cSQL::IsSubquerySQL(string $sql)
```
* [cSQL::IsSubqueryStatement()](pub-rstoetter-cSQL-cSQL%3A%3AIsSubqueryStatement())
```
      public  static  boolean rstoetter\cSQL\cSQL::IsSubqueryStatement(string $statement)
```
* [cSQL::IsValidFieldName()](pub-rstoetter-cSQL-cSQL%3A%3AIsValidFieldName())
```
      public  static  boolean rstoetter\cSQL\cSQL::IsValidFieldName(string $column_name, boolean $allow_points)
```
* [cSQL::PositionEndFunctionSQL()](pub-rstoetter-cSQL-cSQL%3A%3APositionEndFunctionSQL())
```
      public  static  mixed rstoetter\cSQL\cSQL::PositionEndFunctionSQL(\rstoetter\cSQL\string $sql)
```
* [cSQL::RemoveAlias()](pub-rstoetter-cSQL-cSQL%3A%3ARemoveAlias())
```
      public  static  string rstoetter\cSQL\cSQL::RemoveAlias(string $table_name)
```
* [cSQL::RemoveAll()](pub-rstoetter-cSQL-cSQL%3A%3ARemoveAll())
```
      public  static  string rstoetter\cSQL\cSQL::RemoveAll(string $field_name_full)
```
* [cSQL::RemoveEscapes()](pub-rstoetter-cSQL-cSQL%3A%3ARemoveEscapes())
```
      public  static  string rstoetter\cSQL\cSQL::RemoveEscapes(string $name)
```
* [cSQL::RemoveFunctions()](pub-rstoetter-cSQL-cSQL%3A%3ARemoveFunctions())
```
      public  static  string rstoetter\cSQL\cSQL::RemoveFunctions(string $expression)
```
* [cSQL::RemoveQualification()](pub-rstoetter-cSQL-cSQL%3A%3ARemoveQualification())
```
      public  static  string rstoetter\cSQL\cSQL::RemoveQualification(string $org_field_name, boolean $remove_alias)
```
* [cSQL::SchemaNameIn()](pub-rstoetter-cSQL-cSQL%3A%3ASchemaNameIn())
```
      public  static  string rstoetter\cSQL\cSQL::SchemaNameIn(string $field_name_qualified)
```
* [cSQL::SetExtraIdentifier()](pub-rstoetter-cSQL-cSQL%3A%3ASetExtraIdentifier())
```
      public  static  mixed rstoetter\cSQL\cSQL::SetExtraIdentifier(string $str)
```
* [cSQL::SetExtraStartIdentifier()](pub-rstoetter-cSQL-cSQL%3A%3ASetExtraStartIdentifier())
```
      public  static  mixed rstoetter\cSQL\cSQL::SetExtraStartIdentifier(string $str)
```
* [cSQL::SplitQualifiedFieldname()](pub-rstoetter-cSQL-cSQL%3A%3ASplitQualifiedFieldname())
```
      public  static  mixed rstoetter\cSQL\cSQL::SplitQualifiedFieldname($org_fieldname, string $schema_name, string $table_name, string $field_name, string $alias)
```
* [cSQL::SqlDate2DateTime()](pub-rstoetter-cSQL-cSQL%3A%3ASqlDate2DateTime())
```
      public  static  \rstoetter\cSQL\DateTime|null rstoetter\cSQL\cSQL::SqlDate2DateTime(string|null $sql_date)
```
* [cSQL::SqlDateTime2DateTime()](pub-rstoetter-cSQL-cSQL%3A%3ASqlDateTime2DateTime())
```
      public  static  \rstoetter\cSQL\DateTime|null rstoetter\cSQL\cSQL::SqlDateTime2DateTime(string|null $sql_datetime)
```
* [cSQL::SqlTime2DateTime()](pub-rstoetter-cSQL-cSQL%3A%3ASqlTime2DateTime())
```
      public  static  \rstoetter\cSQL\DateTime|null rstoetter\cSQL\cSQL::SqlTime2DateTime(string|null $sql_time)
```
* [cSQL::TableNameIn()](pub-rstoetter-cSQL-cSQL%3A%3ATableNameIn())
```
      public  static  string rstoetter\cSQL\cSQL::TableNameIn(string $field_name_qualified)
```
