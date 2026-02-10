# RowCollection.Insert Method

> **Summary:** Inserts the row at the specified index.


| | RowCollectionInsert Method |
|---|---|

 
> **Summary:** Inserts the row at the specified index.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void Insert(
	int index,
	Row row
)Public Sub Insert ( 
	index As Integer,
	row As Row
)
```

 
#### Parameters
 index Type: System Int32 
 The index to insert the row at. row Type: Ranorex.Core.Data Row 
 The row to insert. 
#### Implements
 IList T Insert(Int32, T) 
 Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If row is null . |
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | index is not a valid index in the collection. |

 See Also 
#### Reference
 RowCollection Class Ranorex.Core.Data Namespace