# RxPath.ChangePrefix Method (RxPath, RxPath, RxPath)

> **Summary:** Changes a given prefix of an RxPath to a new prefix.


| | RxPathChangePrefix Method (RxPath, RxPath, RxPath) |
|---|---|

 
> **Summary:** Changes a given prefix of an RxPath to a new prefix.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static RxPath ChangePrefix(
	RxPath path,
	RxPath oldPrefix,
	RxPath newPrefix
)Public Shared Function ChangePrefix ( 
	path As RxPath,
	oldPrefix As RxPath,
	newPrefix As RxPath
) As RxPath
```

 
#### Parameters
 path Type: Ranorex.Core RxPath 
 The path to change. oldPrefix Type: Ranorex.Core RxPath 
 The old prefix. newPrefix Type: Ranorex.Core RxPath 
 The new prefix. 
#### Return Value
 Type: RxPath 
 The path with the changed prefix. Exceptions 
| Exception | Condition |
|---|---|
| [RxPathException](../Ranorex/T_Ranorex_RxPathException.md) | If oldPrefix is not a prefix of the supplied path. |

 See Also 
#### Reference
 RxPath Class ChangePrefix Overload Ranorex.Core Namespace