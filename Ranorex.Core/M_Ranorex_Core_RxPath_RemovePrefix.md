# RxPath.RemovePrefix Method

> **Summary:** Removes a given prefix from a specific path.


| | RxPathRemovePrefix Method |
|---|---|

 
> **Summary:** Removes a given prefix from a specific path.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static RxPath RemovePrefix(
	RxPath path,
	RxPath prefix,
	bool fastNoCheck
)Public Shared Function RemovePrefix ( 
	path As RxPath,
	prefix As RxPath,
	fastNoCheck As Boolean
) As RxPath
```

 
#### Parameters
 path Type: Ranorex.Core RxPath 
 The path to remove the prefix from. prefix Type: Ranorex.Core RxPath 
 The prefix to remove. fastNoCheck Type: System Boolean 
 Assumes that the supplied prefix is valid. 
#### Return Value
 Type: RxPath 
 The path without the prefix. Exceptions 
| Exception | Condition |
|---|---|
| [RxPathException](../Ranorex/T_Ranorex_RxPathException.md) | If prefix is not a prefix of the supplied path. |

 See Also 
#### Reference
 RxPath Class Ranorex.Core Namespace