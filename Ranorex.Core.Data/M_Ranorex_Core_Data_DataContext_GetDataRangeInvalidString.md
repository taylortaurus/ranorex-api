# DataContext.GetDataRangeInvalidString Method (Int32, Int32)

> **Summary:** Checks if the data range is valid and returns an error message (using one-based indexing) if it is not.


| | DataContextGetDataRangeInvalidString Method (Int32, Int32) |
|---|---|

 
> **Summary:** Checks if the data range is valid and returns an error message (using one-based indexing) if it is not.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic string GetDataRangeInvalidString(
	int min,
	int max
)Public Function GetDataRangeInvalidString ( 
	min As Integer,
	max As Integer
) As String
```

 
#### Parameters
 min Type: System Int32 
 The minimum row index. max Type: System Int32 
 The maximum row index. 
#### Return Value
 Type: String 
 An error message if the data range is not valid; otherwise, null . 
#### Implements
 IDataContext GetDataRangeInvalidString(Int32, Int32) 
 Remarks One-based indexing is used for the error message (not for the min or max values). See Also 
#### Reference
 DataContext Class GetDataRangeInvalidString Overload Ranorex.Core.Data Namespace