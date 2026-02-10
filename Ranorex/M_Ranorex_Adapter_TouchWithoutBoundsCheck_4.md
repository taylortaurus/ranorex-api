# Adapter.TouchWithoutBoundsCheck Method (Int32, Location, Duration)

> **Summary:** Performs a touch action on the adapter, without reporting a warning if the location is outside the element.


| | AdapterTouchWithoutBoundsCheck Method (Int32, Location, Duration) |
|---|---|

 
> **Summary:** Performs a touch action on the adapter, without reporting a warning if the location is outside the element.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void TouchWithoutBoundsCheck(
	int pointer,
	Location location,
	Duration touchDuration
)Public Sub TouchWithoutBoundsCheck ( 
	pointer As Integer,
	location As Location,
	touchDuration As Duration
)
```

 
#### Parameters
 pointer Type: System Int32 
 The pointer identifier to use, with zero being the default pointer. location Type: Ranorex Location 
 The location to touch at. touchDuration Type: Ranorex Duration 
 The duration between the down and up phase of the touch. See Also 
#### Reference
 Adapter Class TouchWithoutBoundsCheck Overload Ranorex Namespace