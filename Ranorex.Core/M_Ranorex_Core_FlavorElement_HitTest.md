# FlavorElement.HitTest Method

> **Summary:** Performs an optional hit test on a point within the element's rectangle. The default implementation returns 'true'.


| | FlavorElementHitTest Method |
|---|---|

 
> **Summary:** Performs an optional hit test on a point within the element's rectangle. The default implementation returns 'true'.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyprotected virtual bool HitTest(
	Point localPoint
)Protected Overridable Function HitTest ( 
	localPoint As Point
) As Boolean
```

 
#### Parameters
 localPoint Type: System.Drawing Point 
 The point in local coordinates. 
#### Return Value
 Type: Boolean 
 Returns true if the point is within the element, otherwise false. Remarks This should return 'false' if the point is transparent regarding to mouse clicks. See Also 
#### Reference
 FlavorElement Class Ranorex.Core Namespace