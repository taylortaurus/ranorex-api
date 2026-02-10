# DataContext.SetRange Method (Int32, Int32)

> **Summary:** Sets the range of rows in the data Source that should be enumerated.


| | DataContextSetRange Method (Int32, Int32) |
|---|---|

 
> **Summary:** Sets the range of rows in the data [Source](P_Ranorex_Core_Data_DataContext_Source.md) that should be enumerated.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void SetRange(
	int min,
	int max
)Public Sub SetRange ( 
	min As Integer,
	max As Integer
)
```

 
#### Parameters
 min Type: System Int32 
 The minimum row index. max Type: System Int32 
 The maximum row index. 
#### Implements
 IDataContext SetRange(Int32, Int32) 
 Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the specified range is not valid. |

 See Also 
#### Reference
 DataContext Class SetRange Overload Ranorex.Core.Data Namespace