# Row Constructor (Object[], RowCollection)

> **Summary:** Initializes a new instance of the Row class.


| | Row Constructor (Object, RowCollection) |
|---|---|

 
> **Summary:** Initializes a new instance of the [Row](T_Ranorex_Core_Data_Row.md) class.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Row(
	Object[] values,
	RowCollection owner
)Public Sub New ( 
	values As Object(),
	owner As RowCollection
)
```

 
#### Parameters
 values Type: System Object 
 The Object values of the row to create. The values will be converted using 
```csharp
CopyConvert.ToString(value, CultureInfo.InvariantCulture)
```

 . owner Type: Ranorex.Core.Data RowCollection 
 The RowCollection this row belongs to or null if the row is not yet bound to a collection. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If values is null . |

 See Also 
#### Reference
 Row Class Row Overload Ranorex.Core.Data Namespace