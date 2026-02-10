# Adapter.TouchMove Method (Int32, Location, Duration)

> **Summary:** Performs a touch move action on the adapter. This adds a move to the specified location with finger/mouse pressed.


| | AdapterTouchMove Method (Int32, Location, Duration) |
|---|---|

 
> **Summary:** Performs a touch move action on the adapter. This adds a move to the specified location with finger/mouse pressed.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void TouchMove(
	int pointerId,
	Location location,
	Duration moveTime
)Public Sub TouchMove ( 
	pointerId As Integer,
	location As Location,
	moveTime As Duration
)
```

 
#### Parameters
 pointerId Type: System Int32 
 The pointer id to use. location Type: Ranorex Location 
 The location to touch at. moveTime Type: Ranorex Duration 
 The time it takes to move the cursor to the target point. See Also 
#### Reference
 Adapter Class TouchMove Overload Ranorex Namespace Adapter TouchStart(Int32, Location)