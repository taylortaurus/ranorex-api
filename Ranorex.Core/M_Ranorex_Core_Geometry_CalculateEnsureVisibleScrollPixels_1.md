# Geometry.CalculateEnsureVisibleScrollPixels Method (Rectangle, Rectangle, Boolean)

> **Summary:** Calculates scroll pixels for EnsureVisible operations.


| | GeometryCalculateEnsureVisibleScrollPixels Method (Rectangle, Rectangle, Boolean) |
|---|---|

 
> **Summary:** Calculates scroll pixels for EnsureVisible operations.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Point CalculateEnsureVisibleScrollPixels(
	Rectangle container,
	Rectangle item,
	bool favorTopLeft
)Public Shared Function CalculateEnsureVisibleScrollPixels ( 
	container As Rectangle,
	item As Rectangle,
	favorTopLeft As Boolean
) As Point
```

 
#### Parameters
 container Type: System.Drawing Rectangle 
 A container rectangle. item Type: System.Drawing Rectangle 
 An item rectangle. favorTopLeft Type: System Boolean 
 If set to true , the top-left corner of the item is made visible if the whole item cannot be made visible. 
#### Return Value
 Type: Point 
 The pixels the containers needs to be scrolled in order to make the item visible. See Also 
#### Reference
 Geometry Class CalculateEnsureVisibleScrollPixels Overload Ranorex.Core Namespace