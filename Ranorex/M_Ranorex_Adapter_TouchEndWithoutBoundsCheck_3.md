# Adapter.TouchEndWithoutBoundsCheck Method (Int32, Location)

> **Summary:** Finishes a multi touch operation on the adapter, without reporting a warning if the location is outside the element.


| | AdapterTouchEndWithoutBoundsCheck Method (Int32, Location) |
|---|---|

 
> **Summary:** Finishes a multi touch operation on the adapter, without reporting a warning if the location is outside the element.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void TouchEndWithoutBoundsCheck(
	int pointerId,
	Location location
)Public Sub TouchEndWithoutBoundsCheck ( 
	pointerId As Integer,
	location As Location
)
```

 
#### Parameters
 pointerId Type: System Int32 
 The pointer id to use. location Type: Ranorex Location 
 The location to touch at. See Also 
#### Reference
 Adapter Class TouchEndWithoutBoundsCheck Overload Ranorex Namespace Adapter TouchStart(Int32, Location)