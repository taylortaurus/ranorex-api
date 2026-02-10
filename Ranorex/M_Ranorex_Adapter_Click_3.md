# Adapter.Click Method (Location, Duration)

> **Summary:** Clicks on the adapter at a specific location.


| | AdapterClick Method (Location, Duration) |
|---|---|

 
> **Summary:** Clicks on the adapter at a specific location.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void Click(
	Location location,
	Duration moveTime
)Public Sub Click ( 
	location As Location,
	moveTime As Duration
)
```

 
#### Parameters
 location Type: Ranorex Location 
 The location to click at. moveTime Type: Ranorex Duration 
 The time after which the mouse should be at the specified position. Remarks If this method is invoked on a mobile element, Touch(Location) will be called internally and only the location argument will be considered. See Also 
#### Reference
 Adapter Class Click Overload Ranorex Namespace