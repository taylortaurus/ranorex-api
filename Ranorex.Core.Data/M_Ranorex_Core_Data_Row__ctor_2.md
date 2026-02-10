# Row Constructor (String[])

> **Summary:** Initializes a new instance of the Row class.


| | Row Constructor (String) |
|---|---|

 
> **Summary:** Initializes a new instance of the [Row](T_Ranorex_Core_Data_Row.md) class.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Row(
	string[] values
)Public Sub New ( 
	values As String()
)
```

 
#### Parameters
 values Type: System String 
 The String values of the row to create. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If values is null . |

 Remarks This constructor overload sets Owner to null . See Also 
#### Reference
 Row Class Row Overload Ranorex.Core.Data Namespace