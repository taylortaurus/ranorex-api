# Adapter.DoubleClickWithoutBoundsCheck Method (Location)

> **Summary:** DoubleClicks on the adapter with the left mouse button at a specific location location, without reporting a warning if the location is outside the element.


| | AdapterDoubleClickWithoutBoundsCheck Method (Location) |
|---|---|

 
> **Summary:** DoubleClicks on the adapter with the left mouse button at a specific location location , without reporting a warning if the location is outside the element.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void DoubleClickWithoutBoundsCheck(
	Location location
)Public Sub DoubleClickWithoutBoundsCheck ( 
	location As Location
)
```

 
#### Parameters
 location Type: Ranorex Location 
 The location to click at. Remarks If this method is invoked on a mobile element, Touch(Location) will be called twice internally. See Also 
#### Reference
 Adapter Class DoubleClickWithoutBoundsCheck Overload Ranorex Namespace