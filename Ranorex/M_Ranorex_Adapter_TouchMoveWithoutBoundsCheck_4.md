# Adapter.TouchMoveWithoutBoundsCheck Method (Int32, Location)

> **Summary:** Performs a touch move action on the adapter, without reporting a warning if the location is outside the element. This adds a move to the specified location with finger/mouse pressed.


| | AdapterTouchMoveWithoutBoundsCheck Method (Int32, Location) |
|---|---|

 
> **Summary:** Performs a touch move action on the adapter, without reporting a warning if the location is outside the element. This adds a move to the specified location with finger/mouse pressed.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void TouchMoveWithoutBoundsCheck(
	int pointerId,
	Location location
)Public Sub TouchMoveWithoutBoundsCheck ( 
	pointerId As Integer,
	location As Location
)
```

 
#### Parameters
 pointerId Type: System Int32 
 The pointer id to use. location Type: Ranorex Location 
 The location to touch at. See Also 
#### Reference
 Adapter Class TouchMoveWithoutBoundsCheck Overload Ranorex Namespace Adapter TouchStart(Int32, Location)