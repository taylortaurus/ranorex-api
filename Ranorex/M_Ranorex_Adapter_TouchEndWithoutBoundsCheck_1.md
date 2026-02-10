# Adapter.TouchEndWithoutBoundsCheck Method (Location, Duration)

> **Summary:** Finishes a multi touch operation on the adapter, without reporting a warning if the location is outside the element.


| | AdapterTouchEndWithoutBoundsCheck Method (Location, Duration) |
|---|---|

 
> **Summary:** Finishes a multi touch operation on the adapter, without reporting a warning if the location is outside the element.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void TouchEndWithoutBoundsCheck(
	Location location,
	Duration moveTime
)Public Sub TouchEndWithoutBoundsCheck ( 
	location As Location,
	moveTime As Duration
)
```

 
#### Parameters
 location Type: Ranorex Location 
 The location to touch at. moveTime Type: Ranorex Duration 
 The time it takes to move the cursor to the target point. See Also 
#### Reference
 Adapter Class TouchEndWithoutBoundsCheck Overload Ranorex Namespace Adapter TouchStart(Location)