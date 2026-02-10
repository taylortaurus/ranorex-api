# Adapter.LongTouchWithoutBoundsCheck Method (Location, Duration)

> **Summary:** Performs a long touch action on the adapter with the specified location, without reporting a warning if the location is outside the element.


| | AdapterLongTouchWithoutBoundsCheck Method (Location, Duration) |
|---|---|

 
> **Summary:** Performs a long touch action on the adapter with the specified location, without reporting a warning if the location is outside the element.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void LongTouchWithoutBoundsCheck(
	Location location,
	Duration touchDuration
)Public Sub LongTouchWithoutBoundsCheck ( 
	location As Location,
	touchDuration As Duration
)
```

 
#### Parameters
 location Type: Ranorex Location 
 The location to touch at. touchDuration Type: Ranorex Duration 
 The duration between the down and up phase of the touch. Remarks If this method is invoked on a local element, Click(MouseButtons, Location) will be called internally performing a click with the right mouse button. See Also 
#### Reference
 Adapter Class LongTouchWithoutBoundsCheck Overload Ranorex Namespace