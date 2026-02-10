# ColumnCollection.RemoveAt Method

> **Summary:** Removes the ColumnHeader at the specified index.


| | ColumnCollectionRemoveAt Method |
|---|---|

 
> **Summary:** Removes the ColumnHeader at the specified index.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void RemoveAt(
	int index
)Public Sub RemoveAt ( 
	index As Integer
)
```

 
#### Parameters
 index Type: System Int32 
 The zero-based index of the ColumnHeader to remove. 
#### Implements
 IList T RemoveAt(Int32) 
 Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | index is not a valid index in the collection. |
| [NotSupportedException](https://docs.microsoft.com/dotnet/api/system.notsupportedexception) | The collection is read-only. |

 See Also 
#### Reference
 ColumnCollection Class Ranorex.Core.Data Namespace