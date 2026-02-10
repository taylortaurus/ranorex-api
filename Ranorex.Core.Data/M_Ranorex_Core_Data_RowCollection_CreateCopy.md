# RowCollection.CreateCopy Method

> **Summary:** Creates a deep copy of this collection.


| | RowCollectionCreateCopy Method |
|---|---|

 
> **Summary:** Creates a deep copy of this collection.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic RowCollection CreateCopy(
	ColumnCollection columns
)Public Function CreateCopy ( 
	columns As ColumnCollection
) As RowCollection
```

 
#### Parameters
 columns Type: Ranorex.Core.Data ColumnCollection 
 The column collection the copied collection is bound to. 
#### Return Value
 Type: RowCollection 
 A new row collection bound to columns and containing rows with the same values as the rows in this collection. See Also 
#### Reference
 RowCollection Class Ranorex.Core.Data Namespace