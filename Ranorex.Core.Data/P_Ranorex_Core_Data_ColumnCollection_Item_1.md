# ColumnCollection.Item Property (String)

> **Summary:** Gets the Column with the specified ColumnHeader name.


| | ColumnCollectionItem Property (String) |
|---|---|

 
> **Summary:** Gets the [Column](T_Ranorex_Core_Data_Column.md) with the specified ColumnHeader name.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Column this[
	string columnName
] { get; }Public ReadOnly Default Property Item ( 
	columnName As String
) As Column
	Get
```

 
#### Parameters
 columnName Type: System String 
 The name of the ColumnHeader to get. 
#### Property Value
 Type: Column Exceptions 
| Exception | Condition |
|---|---|
| [KeyNotFoundException](https://docs.microsoft.com/dotnet/api/system.collections.generic.keynotfoundexception) | If this collection does not contain a ColumnHeader with the specified name. |

 See Also 
#### Reference
 ColumnCollection Class Item Overload Ranorex.Core.Data Namespace