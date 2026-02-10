# Adapter.TouchMoveWithoutBoundsCheck Method (Location, Duration)

> **Summary:** Performs a touch move action on the adapter, without reporting a warning if the location is outside the element. This adds a move to the specified location with finger/mouse pressed.


| | AdapterTouchMoveWithoutBoundsCheck Method (Location, Duration) |
|---|---|

 
> **Summary:** Performs a touch move action on the adapter, without reporting a warning if the location is outside the element. This adds a move to the specified location with finger/mouse pressed.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void TouchMoveWithoutBoundsCheck(
	Location location,
	Duration moveTime
)Public Sub TouchMoveWithoutBoundsCheck ( 
	location As Location,
	moveTime As Duration
)
```

 
#### Parameters
 location Type: Ranorex Location 
 The location to touch at. moveTime Type: Ranorex Duration 
 The time it takes to move the cursor to the target point. See Also 
#### Reference
 Adapter Class TouchMoveWithoutBoundsCheck Overload Ranorex Namespace Adapter TouchStart(Location)