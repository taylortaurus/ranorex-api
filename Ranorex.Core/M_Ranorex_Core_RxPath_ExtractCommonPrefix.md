# RxPath.ExtractCommonPrefix Method

> **Summary:** Extracts the longest common prefix from a list of RxPaths.


| | RxPathExtractCommonPrefix Method |
|---|---|

 
> **Summary:** Extracts the longest common prefix from a list of RxPaths.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static RxPath ExtractCommonPrefix(
	IList<RxPath> paths
)Public Shared Function ExtractCommonPrefix ( 
	paths As IList(Of RxPath)
) As RxPath
```

 
#### Parameters
 paths Type: System.Collections.Generic IList RxPath 
 A list of paths to extract the prefix from. 
#### Return Value
 Type: RxPath 
 The longest common prefix of the specified paths. Remarks It is not allowed to mix relative and absolute paths in the list. See Also 
#### Reference
 RxPath Class Ranorex.Core Namespace