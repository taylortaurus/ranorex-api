# DataContext.SetRange Method (DataRange)

> **Summary:** Sets the range of rows in the data Source that should be enumerated.


| | DataContextSetRange Method (DataRange) |
|---|---|

 
> **Summary:** Sets the range of rows in the data [Source](P_Ranorex_Core_Data_DataContext_Source.md) that should be enumerated.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void SetRange(
	DataRange dataRange
)Public Sub SetRange ( 
	dataRange As DataRange
)
```

 
#### Parameters
 dataRange Type: Ranorex.Core.Testing DataRange 
 The range thas should be enumerated. 
#### Implements
 IDataContext SetRange(DataRange) 
 Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If the given [DataRange](../Ranorex.Core.Testing/T_Ranorex_Core_Testing_DataRange.md) is null. |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the given [DataRange](../Ranorex.Core.Testing/T_Ranorex_Core_Testing_DataRange.md) is not valid. |

 See Also 
#### Reference
 DataContext Class SetRange Overload Ranorex.Core.Data Namespace