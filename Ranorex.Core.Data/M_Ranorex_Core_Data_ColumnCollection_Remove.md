# ColumnCollection.Remove Method

> **Summary:** Removes the first occurrence of the specified column.


| | ColumnCollectionRemove Method |
|---|---|

 
> **Summary:** Removes the first occurrence of the specified column.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic bool Remove(
	Column column
)Public Function Remove ( 
	column As Column
) As Boolean
```

 
#### Parameters
 column Type: Ranorex.Core.Data Column 
 The ColumnHeader to remove from the collection. 
#### Return Value
 Type: Boolean 
 true if the ColumnHeader was successfully removed from the collection; otherwise, false . This method also returns false if the ColumnHeader is not found in the original collection. 
#### Implements
 ICollection T Remove(T) 
 Exceptions 
| Exception | Condition |
|---|---|
| [NotSupportedException](https://docs.microsoft.com/dotnet/api/system.notsupportedexception) | The collection is read-only. |

 See Also 
#### Reference
 ColumnCollection Class Ranorex.Core.Data Namespace