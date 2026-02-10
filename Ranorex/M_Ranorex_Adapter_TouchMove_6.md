# Adapter.TouchMove Method (Int32, Int32)

> **Summary:** Performs a touch move action on the adapter. This adds a move to the specified location with finger/mouse pressed.


| | AdapterTouchMove Method (Int32, Int32) |
|---|---|

 
> **Summary:** Performs a touch move action on the adapter. This adds a move to the specified location with finger/mouse pressed.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void TouchMove(
	int x,
	int y
)Public Sub TouchMove ( 
	x As Integer,
	y As Integer
)
```

 
#### Parameters
 x Type: System Int32 
 X-Coordinate to click within the element rectangle in pixels. If the value is greater than the width of the element the touch will be performed outside the element. y Type: System Int32 
 Y-Coordinate to click within the element rectangle in pixels. If the value is greater than the height of the element the touch will be performed outside the element. See Also 
#### Reference
 Adapter Class TouchMove Overload Ranorex Namespace Adapter TouchStart(Int32, Int32)