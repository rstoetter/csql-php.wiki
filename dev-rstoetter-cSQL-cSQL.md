rstoetter\cSQL\cSQL - of API Reference dev
-------


* Class name: cSQL
* Namespace: rstoetter\cSQL







## constants of class cSQL
----------


## properties of class cSQL
----------


*   static  public [cSQL::$m_id_extra](dev-rstoetter-cSQL-cSQL%3A%3A%24m_id_extra)
*   static  public [cSQL::$m_id_start_extra](dev-rstoetter-cSQL-cSQL%3A%3A%24m_id_start_extra)

## methods of class cSQL
-------

* [cSQL::AddFunction()](dev-rstoetter-cSQL-cSQL%3A%3AAddFunction())
```
      public  static  mixed rstoetter\cSQL\cSQL::AddFunction(string $column_name, string $function_pre, string $function_post)
```
* [cSQL::CheckedFieldName()](dev-rstoetter-cSQL-cSQL%3A%3ACheckedFieldName())
```
      public  static  mixed rstoetter\cSQL\cSQL::CheckedFieldName(\rstoetter\cSQL\string $field_name, \rstoetter\cSQL\bool $allow_subquery, \rstoetter\cSQL\bool $allow_function)
```
* [cSQL::CombineFieldName()](dev-rstoetter-cSQL-cSQL%3A%3ACombineFieldName())
```
      public  static  string rstoetter\cSQL\cSQL::CombineFieldName(string $schema_name, string $table_name, string $field_name)
```
* [cSQL::ContainsSpace()](dev-rstoetter-cSQL-cSQL%3A%3AContainsSpace())
```
      private  static  mixed rstoetter\cSQL\cSQL::ContainsSpace(\rstoetter\cSQL\string $str)
```
* [cSQL::DotCount()](dev-rstoetter-cSQL-cSQL%3A%3ADotCount())
```
      public  static  integer rstoetter\cSQL\cSQL::DotCount(string $str)
```
* [cSQL::FieldNameIn()](dev-rstoetter-cSQL-cSQL%3A%3AFieldNameIn())
```
      public  static  string rstoetter\cSQL\cSQL::FieldNameIn(string $field_name_qualified)
```
* [cSQL::FormatStatement()](dev-rstoetter-cSQL-cSQL%3A%3AFormatStatement())
```
      public  static  string rstoetter\cSQL\cSQL::FormatStatement(string $sql)
```
* [cSQL::GetAliasFromTablename()](dev-rstoetter-cSQL-cSQL%3A%3AGetAliasFromTablename())
```
      public  static  string rstoetter\cSQL\cSQL::GetAliasFromTablename(string $table_name)
```
* [cSQL::GetAliasOrRealFieldname()](dev-rstoetter-cSQL-cSQL%3A%3AGetAliasOrRealFieldname())
```
      public  static  string rstoetter\cSQL\cSQL::GetAliasOrRealFieldname(string $field_name, string $table_definition)
```
* [cSQL::GetRealFieldname()](dev-rstoetter-cSQL-cSQL%3A%3AGetRealFieldname())
```
      public  static  string rstoetter\cSQL\cSQL::GetRealFieldname(string $field_name, string $table_definition)
```
* [cSQL::HasAlias()](dev-rstoetter-cSQL-cSQL%3A%3AHasAlias())
```
      public  static  boolean rstoetter\cSQL\cSQL::HasAlias(string $column_name)
```
* [cSQL::IsEscaped()](dev-rstoetter-cSQL-cSQL%3A%3AIsEscaped())
```
      public  static  boolean rstoetter\cSQL\cSQL::IsEscaped(string $name)
```
* [cSQL::IsExtraIdentifier()](dev-rstoetter-cSQL-cSQL%3A%3AIsExtraIdentifier())
```
      protected  static  boolean rstoetter\cSQL\cSQL::IsExtraIdentifier(string $chr)
```
* [cSQL::IsExtraStartIdentifier()](dev-rstoetter-cSQL-cSQL%3A%3AIsExtraStartIdentifier())
```
      public  static  boolean rstoetter\cSQL\cSQL::IsExtraStartIdentifier(string $chr)
```
* [cSQL::IsFunctionSQL()](dev-rstoetter-cSQL-cSQL%3A%3AIsFunctionSQL())
```
      public  static  mixed rstoetter\cSQL\cSQL::IsFunctionSQL(\rstoetter\cSQL\string $sql)
```
* [cSQL::IsJoin()](dev-rstoetter-cSQL-cSQL%3A%3AIsJoin())
```
      public  static  boolean rstoetter\cSQL\cSQL::IsJoin(string $table_name)
```
* [cSQL::IsQualified()](dev-rstoetter-cSQL-cSQL%3A%3AIsQualified())
```
      public  static  boolean rstoetter\cSQL\cSQL::IsQualified(string $field_name)
```
* [cSQL::IsSqlZeroDate()](dev-rstoetter-cSQL-cSQL%3A%3AIsSqlZeroDate())
```
      public  static  boolean rstoetter\cSQL\cSQL::IsSqlZeroDate(string|null $sql_date)
```
* [cSQL::IsSqlZeroDateTime()](dev-rstoetter-cSQL-cSQL%3A%3AIsSqlZeroDateTime())
```
      public  static  boolean rstoetter\cSQL\cSQL::IsSqlZeroDateTime(string|null $sql_datetime)
```
* [cSQL::IsSqlZeroTime()](dev-rstoetter-cSQL-cSQL%3A%3AIsSqlZeroTime())
```
      public  static  boolean rstoetter\cSQL\cSQL::IsSqlZeroTime(string|null $sql_time)
```
* [cSQL::IsSubquerySQL()](dev-rstoetter-cSQL-cSQL%3A%3AIsSubquerySQL())
```
      public  static  boolean rstoetter\cSQL\cSQL::IsSubquerySQL(string $sql)
```
* [cSQL::IsSubqueryStatement()](dev-rstoetter-cSQL-cSQL%3A%3AIsSubqueryStatement())
```
      public  static  boolean rstoetter\cSQL\cSQL::IsSubqueryStatement(string $statement)
```
* [cSQL::IsValidFieldName()](dev-rstoetter-cSQL-cSQL%3A%3AIsValidFieldName())
```
      public  static  boolean rstoetter\cSQL\cSQL::IsValidFieldName(string $column_name, boolean $allow_points)
```
* [cSQL::PositionEndFunctionSQL()](dev-rstoetter-cSQL-cSQL%3A%3APositionEndFunctionSQL())
```
      public  static  mixed rstoetter\cSQL\cSQL::PositionEndFunctionSQL(\rstoetter\cSQL\string $sql)
```
* [cSQL::PositionEndingBraceSQL()](dev-rstoetter-cSQL-cSQL%3A%3APositionEndingBraceSQL())
```
      private  static  mixed rstoetter\cSQL\cSQL::PositionEndingBraceSQL(\rstoetter\cSQL\string $str)
```
* [cSQL::RemoveAlias()](dev-rstoetter-cSQL-cSQL%3A%3ARemoveAlias())
```
      public  static  string rstoetter\cSQL\cSQL::RemoveAlias(string $table_name)
```
* [cSQL::RemoveAll()](dev-rstoetter-cSQL-cSQL%3A%3ARemoveAll())
```
      public  static  string rstoetter\cSQL\cSQL::RemoveAll(string $field_name_full)
```
* [cSQL::RemoveEscapes()](dev-rstoetter-cSQL-cSQL%3A%3ARemoveEscapes())
```
      public  static  string rstoetter\cSQL\cSQL::RemoveEscapes(string $name)
```
* [cSQL::RemoveFunctions()](dev-rstoetter-cSQL-cSQL%3A%3ARemoveFunctions())
```
      public  static  string rstoetter\cSQL\cSQL::RemoveFunctions(string $expression)
```
* [cSQL::RemoveQualification()](dev-rstoetter-cSQL-cSQL%3A%3ARemoveQualification())
```
      public  static  string rstoetter\cSQL\cSQL::RemoveQualification(string $org_field_name, boolean $remove_alias)
```
* [cSQL::SchemaNameIn()](dev-rstoetter-cSQL-cSQL%3A%3ASchemaNameIn())
```
      public  static  string rstoetter\cSQL\cSQL::SchemaNameIn(string $field_name_qualified)
```
* [cSQL::SetExtraIdentifier()](dev-rstoetter-cSQL-cSQL%3A%3ASetExtraIdentifier())
```
      public  static  mixed rstoetter\cSQL\cSQL::SetExtraIdentifier(string $str)
```
* [cSQL::SetExtraStartIdentifier()](dev-rstoetter-cSQL-cSQL%3A%3ASetExtraStartIdentifier())
```
      public  static  mixed rstoetter\cSQL\cSQL::SetExtraStartIdentifier(string $str)
```
* [cSQL::SplitQualifiedFieldname()](dev-rstoetter-cSQL-cSQL%3A%3ASplitQualifiedFieldname())
```
      public  static  mixed rstoetter\cSQL\cSQL::SplitQualifiedFieldname($org_fieldname, string $schema_name, string $table_name, string $field_name, string $alias)
```
* [cSQL::SqlDate2DateTime()](dev-rstoetter-cSQL-cSQL%3A%3ASqlDate2DateTime())
```
      public  static  \rstoetter\cSQL\DateTime|null rstoetter\cSQL\cSQL::SqlDate2DateTime(string|null $sql_date)
```
* [cSQL::SqlDateTime2DateTime()](dev-rstoetter-cSQL-cSQL%3A%3ASqlDateTime2DateTime())
```
      public  static  \rstoetter\cSQL\DateTime|null rstoetter\cSQL\cSQL::SqlDateTime2DateTime(string|null $sql_datetime)
```
* [cSQL::SqlTime2DateTime()](dev-rstoetter-cSQL-cSQL%3A%3ASqlTime2DateTime())
```
      public  static  \rstoetter\cSQL\DateTime|null rstoetter\cSQL\cSQL::SqlTime2DateTime(string|null $sql_time)
```
* [cSQL::TableNameIn()](dev-rstoetter-cSQL-cSQL%3A%3ATableNameIn())
```
      public  static  string rstoetter\cSQL\cSQL::TableNameIn(string $field_name_qualified)
```
* [cSQL::is_ctype_dbfield()](dev-rstoetter-cSQL-cSQL%3A%3Ais_ctype_dbfield())
```
      private  static  boolean rstoetter\cSQL\cSQL::is_ctype_dbfield(string $chr)
```
* [cSQL::is_ctype_identifier()](dev-rstoetter-cSQL-cSQL%3A%3Ais_ctype_identifier())
```
      private  static  boolean rstoetter\cSQL\cSQL::is_ctype_identifier(string $chr)
```
* [cSQL::is_ctype_identifier_start()](dev-rstoetter-cSQL-cSQL%3A%3Ais_ctype_identifier_start())
```
      private  static  boolean rstoetter\cSQL\cSQL::is_ctype_identifier_start(string $chr)
```
* [cSQL::is_ctype_sonderzeichen()](dev-rstoetter-cSQL-cSQL%3A%3Ais_ctype_sonderzeichen())
```
      private  static  boolean rstoetter\cSQL\cSQL::is_ctype_sonderzeichen(string $chr)
```
