# Adapter.TouchMoveWithoutBoundsCheck Method (Int32, Int32, Duration)

> **Summary:** Performs a touch move action on the adapter, without reporting a warning if the location is outside the element. This adds a move to the specified location with finger/mouse pressed.


| | AdapterTouchMoveWithoutBoundsCheck Method (Int32, Int32, Duration) |
|---|---|

 
> **Summary:** Performs a touch move action on the adapter, without reporting a warning if the location is outside the element. This adds a move to the specified location with finger/mouse pressed.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void TouchMoveWithoutBoundsCheck(
	int x,
	int y,
	Duration moveTime
)Public Sub TouchMoveWithoutBoundsCheck ( 
	x As Integer,
	y As Integer,
	moveTime As Duration
)
```

 
#### Parameters
 x Type: System Int32 
 X-Coordinate to click within the element rectangle in pixels. If the value is greater than the width of the element the touch will be performed outside the element. y Type: System Int32 
 Y-Coordinate to click within the element rectangle in pixels. If the value is greater than the height of the element the touch will be performed outside the element. moveTime Type: Ranorex Duration 
 The timespan between the first and the second position update of the event. See Also 
#### Reference
 Adapter Class TouchMoveWithoutBoundsCheck Overload Ranorex Namespace Adapter TouchStart(Int32, Int32)