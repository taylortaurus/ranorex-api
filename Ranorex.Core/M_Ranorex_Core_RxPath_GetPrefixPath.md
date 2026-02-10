# RxPath.GetPrefixPath Method

> **Summary:** Returns a path with the specified number of prefix steps


| | RxPathGetPrefixPath Method |
|---|---|

 
> **Summary:** Returns a path with the specified number of prefix steps
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static RxPath GetPrefixPath(
	RxPath path,
	int len
)Public Shared Function GetPrefixPath ( 
	path As RxPath,
	len As Integer
) As RxPath
```

 
#### Parameters
 path Type: Ranorex.Core RxPath 
 The path to create the parent path from. len Type: System Int32 
 The number of steps for the prefix. 
#### Return Value
 Type: RxPath 
 Returns a path with the specified prefix length. See Also 
#### Reference
 RxPath Class Ranorex.Core Namespace