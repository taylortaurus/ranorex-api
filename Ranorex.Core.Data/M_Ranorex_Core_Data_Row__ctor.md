# Row Constructor (Object[])

> **Summary:** Initializes a new instance of the Row class.


| | Row Constructor (Object) |
|---|---|

 
> **Summary:** Initializes a new instance of the [Row](T_Ranorex_Core_Data_Row.md) class.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Row(
	Object[] values
)Public Sub New ( 
	values As Object()
)
```

 
#### Parameters
 values Type: System Object 
 The Object values of the row to create. The values will be converted using 
```csharp
CopyConvert.ToString(value, CultureInfo.InvariantCulture)
```

 . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If values is null . |

 Remarks This constructor overload sets Owner to null . See Also 
#### Reference
 Row Class Row Overload Ranorex.Core.Data Namespace