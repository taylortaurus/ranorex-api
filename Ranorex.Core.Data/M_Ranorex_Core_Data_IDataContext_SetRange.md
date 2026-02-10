# IDataContext.SetRange Method (DataRange)

> **Summary:** Sets the range of rows in the data Source that should be enumerated.


| | IDataContextSetRange Method (DataRange) |
|---|---|

 
> **Summary:** Sets the range of rows in the data [Source](P_Ranorex_Core_Data_DataContext_Source.md) that should be enumerated.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyvoid SetRange(
	DataRange dataRange
)Sub SetRange ( 
	dataRange As DataRange
)
```

 
#### Parameters
 dataRange Type: Ranorex.Core.Testing DataRange 
 The range thas should be enumerated. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If the given [DataRange](../Ranorex.Core.Testing/T_Ranorex_Core_Testing_DataRange.md) is null. |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the given [DataRange](../Ranorex.Core.Testing/T_Ranorex_Core_Testing_DataRange.md) is not valid. |

 See Also 
#### Reference
 IDataContext Interface SetRange Overload Ranorex.Core.Data Namespace