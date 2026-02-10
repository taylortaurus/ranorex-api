# RowCollection.Remove Method

> **Summary:** Removes the specified row.


| | RowCollectionRemove Method |
|---|---|

 
> **Summary:** Removes the specified row.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic bool Remove(
	Row row
)Public Function Remove ( 
	row As Row
) As Boolean
```

 
#### Parameters
 row Type: Ranorex.Core.Data Row 
 The row to remove. 
#### Return Value
 Type: Boolean 
 true if the row was successfully removed from the collection; otherwise, false . This method also returns false if the row is not found in the original collection. 
#### Implements
 ICollection T Remove(T) 
 See Also 
#### Reference
 RowCollection Class Ranorex.Core.Data Namespace