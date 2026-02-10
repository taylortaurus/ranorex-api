# DataRangeSet.TryCreateFromIndices Method

> **Summary:** Will create a new DataRangeSet from a list of given row indices. E.g. the indices '10,11,12,15,23,24' will result in the DataRangeSet '10-12,15,23-24'.


| | DataRangeSetTryCreateFromIndices Method |
|---|---|

 
> **Summary:** Will create a new [DataRangeSet](T_Ranorex_Core_Testing_DataRangeSet.md) from a list of given row indices. E.g. the indices '10,11,12,15,23,24' will result in the [DataRangeSet](T_Ranorex_Core_Testing_DataRangeSet.md) '10-12,15,23-24'.
 Namespace: Ranorex.Core.Testing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static DataRangeSet TryCreateFromIndices(
	int[] indices
)Public Shared Function TryCreateFromIndices ( 
	indices As Integer()
) As DataRangeSet
```

 
#### Parameters
 indices Type: System Int32 
 The indices to create the DataRangeSet from. 
#### Return Value
 Type: DataRangeSet 
 A new DataRangeSet if indices represents a valid range set, null otherwise. See Also 
#### Reference
 DataRangeSet Class Ranorex.Core.Testing Namespace