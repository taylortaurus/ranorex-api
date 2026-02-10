# Element.FindFromPoint Method (Point, RxPath)

> **Summary:** Find an element by screen location and build its RxPath. The found element is a descendant of this instance or this instance itself.


| | ElementFindFromPoint Method (Point, RxPath) |
|---|---|

 
> **Summary:** Find an element by screen location and build its RxPath. The found element is a descendant of this instance or this instance itself.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Element FindFromPoint(
	Point screenLocation,
	out RxPath resultPath
)Public Function FindFromPoint ( 
	screenLocation As Point,
	<OutAttribute> ByRef resultPath As RxPath
) As Element
```

 
#### Parameters
 screenLocation Type: System.Drawing Point 
 The location where the element is located. resultPath Type: Ranorex.Core RxPath 
 The result RxPath. 
#### Return Value
 Type: Element 
 The element at the specified location or null if nothing was found. 
#### Implements
 IElement FindFromPoint(Point, RxPath ) 
 Remarks This method requires a Ranorex Professional/Premium license. See Also 
#### Reference
 Element Class FindFromPoint Overload Ranorex.Core Namespace