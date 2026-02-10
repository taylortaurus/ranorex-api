# Geometry.CalculateEnsureVisibleScrollPixels Method (Rectangle, Rectangle)

> **Summary:** Calculates scroll pixels for EnsureVisible operations.


| | GeometryCalculateEnsureVisibleScrollPixels Method (Rectangle, Rectangle) |
|---|---|

 
> **Summary:** Calculates scroll pixels for EnsureVisible operations.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Point CalculateEnsureVisibleScrollPixels(
	Rectangle container,
	Rectangle item
)Public Shared Function CalculateEnsureVisibleScrollPixels ( 
	container As Rectangle,
	item As Rectangle
) As Point
```

 
#### Parameters
 container Type: System.Drawing Rectangle 
 A container rectangle. item Type: System.Drawing Rectangle 
 An item rectangle. 
#### Return Value
 Type: Point 
 The pixels the containers needs to be scrolled in order to make the item visible. See Also 
#### Reference
 Geometry Class CalculateEnsureVisibleScrollPixels Overload Ranorex.Core Namespace