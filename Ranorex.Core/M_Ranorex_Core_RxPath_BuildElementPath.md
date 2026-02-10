# RxPath.BuildElementPath Method (Element, Element, PathBuildMode)

> **Summary:** Builds a RanoreXPath for a given element.


| | RxPathBuildElementPath Method (Element, Element, PathBuildMode) |
|---|---|

 
> **Summary:** Builds a RanoreXPath for a given element.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static RxPath BuildElementPath(
	Element relativeParent,
	Element element,
	PathBuildMode mode
)Public Shared Function BuildElementPath ( 
	relativeParent As Element,
	element As Element,
	mode As PathBuildMode
) As RxPath
```

 
#### Parameters
 relativeParent Type: Ranorex.Core Element 
 The ancestor element to which the path should be relative to. If this parameter is null, an absolute path is built. element Type: Ranorex.Core Element 
 The node to build the path for. mode Type: Ranorex.Core PathBuildMode 
 The path building mode. This basically controls the degree of optimization applied to the path. 
#### Return Value
 Type: RxPath 
 The path of the specified element relative to the specified parent element. See Also 
#### Reference
 RxPath Class BuildElementPath Overload Ranorex.Core Namespace