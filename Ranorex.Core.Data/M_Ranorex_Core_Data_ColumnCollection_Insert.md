# ColumnCollection.Insert Method

> **Summary:** Inserts a column at the specified index.


| | ColumnCollectionInsert Method |
|---|---|

 
> **Summary:** Inserts a column at the specified index.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void Insert(
	int index,
	Column column
)Public Sub Insert ( 
	index As Integer,
	column As Column
)
```

 
#### Parameters
 index Type: System Int32 
 The zero-based index at which the column should be inserted. column Type: Ranorex.Core.Data Column 
 The column to insert into the collection. 
#### Implements
 IList T Insert(Int32, T) 
 Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | index is not a valid index in the collection. |
| [NotSupportedException](https://docs.microsoft.com/dotnet/api/system.notsupportedexception) | The collection is read-only. |

 See Also 
#### Reference
 ColumnCollection Class Ranorex.Core.Data Namespace