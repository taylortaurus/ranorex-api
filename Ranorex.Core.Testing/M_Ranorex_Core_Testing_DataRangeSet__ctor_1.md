# DataRangeSet Constructor (IList(DataRange))

> **Summary:** Instantiates a new DataRangeSet with the given ranges.


| | DataRangeSet Constructor (IListDataRange) |
|---|---|

 
> **Summary:** Instantiates a new [DataRangeSet](T_Ranorex_Core_Testing_DataRangeSet.md) with the given ranges.
 Namespace: Ranorex.Core.Testing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic DataRangeSet(
	IList<DataRange> ranges
)Public Sub New ( 
	ranges As IList(Of DataRange)
)
```

 
#### Parameters
 ranges Type: System.Collections.Generic IList DataRange 
 The ranges that will be contained in this set. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If the ranges parameter is null. |

 See Also 
#### Reference
 DataRangeSet Class DataRangeSet Overload Ranorex.Core.Testing Namespace