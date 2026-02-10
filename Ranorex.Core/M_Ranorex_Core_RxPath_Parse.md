# RxPath.Parse Method

> **Summary:** Parses a String into an RxPath.


| | RxPathParse Method |
|---|---|

 
> **Summary:** Parses a [String](https://docs.microsoft.com/dotnet/api/system.string) into an RxPath.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static RxPath Parse(
	string path
)Public Shared Function Parse ( 
	path As String
) As RxPath
```

 
#### Parameters
 path Type: System String 
 The String instance to convert. 
#### Return Value
 Type: RxPath 
 The corresponding RxPath . Exceptions 
| Exception | Condition |
|---|---|
| [RxPathException](../Ranorex/T_Ranorex_RxPathException.md) | Thrown if the path is not valid. |
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If path is null . |

 See Also 
#### Reference
 RxPath Class Ranorex.Core Namespace