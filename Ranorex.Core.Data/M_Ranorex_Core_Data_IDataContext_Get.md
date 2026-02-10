# IDataContext.Get Method (IDataBindingInfo)

> **Summary:** Gets the data value for the specified data binding info


| | IDataContextGet Method (IDataBindingInfo) |
|---|---|

 
> **Summary:** Gets the data value for the specified data binding info
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopystring Get(
	IDataBindingInfo dataBindingInfo
)Function Get ( 
	dataBindingInfo As IDataBindingInfo
) As String
```

 
#### Parameters
 dataBindingInfo Type: IDataBindingInfo 
 The data binding info object to retrieve data for. 
#### Return Value
 Type: String 
 The data for the specified data binding info. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If dataBindingInfo is invalid. |

 See Also 
#### Reference
 IDataContext Interface Get Overload Ranorex.Core.Data Namespace