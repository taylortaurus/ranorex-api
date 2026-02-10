# DataContext.Get Method (String)

> **Summary:** Gets the data value for the specified variable name.


| | DataContextGet Method (String) |
|---|---|

 
> **Summary:** Gets the data value for the specified variable name.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic string Get(
	string variableName
)Public Function Get ( 
	variableName As String
) As String
```

 
#### Parameters
 variableName Type: System String 
 The name of the variable to retrieve data for. 
#### Return Value
 Type: String 
 The data for the specified variable. 
#### Implements
 IDataContext Get(String) 
 Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If variableName is invalid. |

 See Also 
#### Reference
 DataContext Class Get Overload Ranorex.Core.Data Namespace