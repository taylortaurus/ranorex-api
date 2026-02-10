# DataRange.TryCreateFromIndices Method

> **Summary:** Creates a DataRange from a set of indices. The method will check if the indices represent a contineous range and if so will return this range. E.g. '10,11,12' will return the range '10-12' but the indices '10,12' will return null.


| | DataRangeTryCreateFromIndices Method |
|---|---|

 
> **Summary:** Creates a DataRange from a set of indices. The method will check if the indices represent a contineous range and if so will return this range. E.g. '10,11,12' will return the range '10-12' but the indices '10,12' will return null.
 Namespace: Ranorex.Core.Testing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static DataRange TryCreateFromIndices(
	int[] indices
)Public Shared Function TryCreateFromIndices ( 
	indices As Integer()
) As DataRange
```

 
#### Parameters
 indices Type: System Int32 
 The indices that should be used to create the DataRange instance. 
#### Return Value
 Type: DataRange 
 A new DataRange instance if the indices represent a contineous range, null otherwise. See Also 
#### Reference
 DataRange Class Ranorex.Core.Testing Namespace