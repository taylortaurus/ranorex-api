# RxPath Constructor

> **Summary:** Creates a new RanoreXPath instance, using the supplied path.


| | RxPath Constructor |
|---|---|

 
> **Summary:** Creates a new RanoreXPath instance, using the supplied path.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic RxPath(
	string path
)Public Sub New ( 
	path As String
)
```

 
#### Parameters
 path Type: System String 
 The path to be represented by this instance. Exceptions 
| Exception | Condition |
|---|---|
| [RxPathException](../Ranorex/T_Ranorex_RxPathException.md) | Thrown if the path is not valid. |
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If path is null . |

 See Also 
#### Reference
 RxPath Class Ranorex.Core Namespace