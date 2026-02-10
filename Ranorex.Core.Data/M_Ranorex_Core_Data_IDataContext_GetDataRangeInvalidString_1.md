# IDataContext.GetDataRangeInvalidString Method (Int32, Int32, Boolean)

> **Summary:** Checks if the data range is valid and returns an error message if it is not.


| | IDataContextGetDataRangeInvalidString Method (Int32, Int32, Boolean) |
|---|---|

 
> **Summary:** Checks if the data range is valid and returns an error message if it is not.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopystring GetDataRangeInvalidString(
	int min,
	int max,
	bool oneBasedErrorMessage
)Function GetDataRangeInvalidString ( 
	min As Integer,
	max As Integer,
	oneBasedErrorMessage As Boolean
) As String
```

 
#### Parameters
 min Type: System Int32 
 The minimum row index. max Type: System Int32 
 The maximum row index. oneBasedErrorMessage Type: System Boolean 
 If true , one-based indexing is used in the error message (not for the min or max values); otherwise zero-based indexing is used. 
#### Return Value
 Type: String 
 An error message if the data range is not valid; otherwise, null . See Also 
#### Reference
 IDataContext Interface GetDataRangeInvalidString Overload Ranorex.Core.Data Namespace