# Geometry.CalculateEnsureVisibleScrollPixelsOnScreen Method

> **Summary:** Calculates scroll pixels for EnsureVisible operations in order to make the item visible on the screen.


| | GeometryCalculateEnsureVisibleScrollPixelsOnScreen Method |
|---|---|

 
> **Summary:** Calculates scroll pixels for EnsureVisible operations in order to make the item visible on the screen.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Point CalculateEnsureVisibleScrollPixelsOnScreen(
	Rectangle item
)Public Shared Function CalculateEnsureVisibleScrollPixelsOnScreen ( 
	item As Rectangle
) As Point
```

 
#### Parameters
 item Type: System.Drawing Rectangle 
 An item rectangle. 
#### Return Value
 Type: Point 
 The pixels a container needs to be scrolled in order to make the item visible on the screen. Note that if you move the container of the item (instead of scrolling), you have to subtract the returned point from the current location of the container. See Also 
#### Reference
 Geometry Class Ranorex.Core Namespace