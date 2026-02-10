# Adapter.MoveToWithoutBoundsCheck Method (Location, Duration)

> **Summary:** Moves the mouse to the specified location in the adapter, without reporting a warning if the location is outside the element.


| | AdapterMoveToWithoutBoundsCheck Method (Location, Duration) |
|---|---|

 
> **Summary:** Moves the mouse to the specified location in the adapter, without reporting a warning if the location is outside the element.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void MoveToWithoutBoundsCheck(
	Location location,
	Duration moveTime
)Public Sub MoveToWithoutBoundsCheck ( 
	location As Location,
	moveTime As Duration
)
```

 
#### Parameters
 location Type: Ranorex Location 
 The location relative to the adapter to move to. moveTime Type: Ranorex Duration 
 The time after which the mouse should be at the specified position. Remarks If this method is invoked on a mobile element, TouchMove(Location) will be called internally and only the location argument will be considered. See Also 
#### Reference
 Adapter Class MoveToWithoutBoundsCheck Overload Ranorex Namespace