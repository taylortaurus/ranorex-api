# Element.FindFromPoint Method (Point)

> **Summary:** Find an element by screen location. The found element is a descendant of this instance or this instance itself.


| | ElementFindFromPoint Method (Point) |
|---|---|

 
> **Summary:** Find an element by screen location. The found element is a descendant of this instance or this instance itself.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Element FindFromPoint(
	Point screenLocation
)Public Function FindFromPoint ( 
	screenLocation As Point
) As Element
```

 
#### Parameters
 screenLocation Type: System.Drawing Point 
 The location where the element is located. 
#### Return Value
 Type: Element 
 The element at the specified location or null if nothing was found. 
#### Implements
 IElement FindFromPoint(Point) 
 Remarks This method requires a Ranorex Professional/Premium license. See Also 
#### Reference
 Element Class FindFromPoint Overload Ranorex.Core Namespace