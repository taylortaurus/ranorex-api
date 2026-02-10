# ColumnCollection.Item Property (Int32)

> **Summary:** Gets or sets the Column at the specified index.


| | ColumnCollectionItem Property (Int32) |
|---|---|

 
> **Summary:** Gets or sets the [Column](T_Ranorex_Core_Data_Column.md) at the specified index.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Column this[
	int index
] { get; set; }Public Default Property Item ( 
	index As Integer
) As Column
	Get
	Set
```

 
#### Parameters
 index Type: System Int32 
 The zero-based index of the ColumnHeader to get or set. 
#### Property Value
 Type: Column 
#### Implements
 IList T Item Int32 
 Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | index is not a valid index in the collection. |
| [NotSupportedException](https://docs.microsoft.com/dotnet/api/system.notsupportedexception) | The property is set and the collection is read-only. |

 See Also 
#### Reference
 ColumnCollection Class Item Overload Ranorex.Core.Data Namespace