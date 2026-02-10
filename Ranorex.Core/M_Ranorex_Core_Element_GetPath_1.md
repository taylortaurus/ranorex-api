# Element.GetPath Method (PathBuildMode, Element)

> **Summary:** Builds an RxPath to the element, relative to another element.


| | ElementGetPath Method (PathBuildMode, Element) |
|---|---|

 
> **Summary:** Builds an RxPath to the element, relative to another element.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic RxPath GetPath(
	PathBuildMode buildMode,
	Element relativeToElement
)Public Function GetPath ( 
	buildMode As PathBuildMode,
	relativeToElement As Element
) As RxPath
```

 
#### Parameters
 buildMode Type: Ranorex.Core PathBuildMode 
 Specifies how the path should be built. (optimization vs. runtime tradeoff) relativeToElement Type: Ranorex.Core Element 
 The element to which the path is relative to. 
#### Return Value
 Type: RxPath 
 The path of the element. 
#### Implements
 IElement GetPath(PathBuildMode, Element) 
 See Also 
#### Reference
 Element Class GetPath Overload Ranorex.Core Namespace