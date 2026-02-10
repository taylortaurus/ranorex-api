# Row.Item Property (String)

> **Summary:** Gets or sets the String value with the specified column name.


| | RowItem Property (String) |
|---|---|

 
> **Summary:** Gets or sets the [String](https://docs.microsoft.com/dotnet/api/system.string) value with the specified column name.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic string this[
	string columnName
] { get; set; }Public Default Property Item ( 
	columnName As String
) As String
	Get
	Set
```

 
#### Parameters
 columnName Type: System String 
 
#### Property Value
 Type: String Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the row is not bound to a row collection or the [Owner](P_Ranorex_Core_Data_Row_Owner.md) row collection is not bound to a column collection. |
| [KeyNotFoundException](https://docs.microsoft.com/dotnet/api/system.collections.generic.keynotfoundexception) | If the associated data table does not contain a column with the specified name. |

 See Also 
#### Reference
 Row Class Item Overload Ranorex.Core.Data Namespace