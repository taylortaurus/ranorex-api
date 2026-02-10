# Adapter.DoubleClickWithoutBoundsCheck Method (MouseButtons, Location)

> **Summary:** DoubleClicks on the adapter with the specified mouse buttons at a specific location location, without reporting a warning if the location is outside the element.


| | AdapterDoubleClickWithoutBoundsCheck Method (MouseButtons, Location) |
|---|---|

 
> **Summary:** DoubleClicks on the adapter with the specified mouse buttons at a specific location location , without reporting a warning if the location is outside the element.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void DoubleClickWithoutBoundsCheck(
	MouseButtons buttons,
	Location location
)Public Sub DoubleClickWithoutBoundsCheck ( 
	buttons As MouseButtons,
	location As Location
)
```

 
#### Parameters
 buttons Type: System.Windows.Forms MouseButtons 
 A bit-wise combination of MouseButtons values that specify the mouse buttons for this action. location Type: Ranorex Location 
 The location to click at. Remarks If this method is invoked on a mobile element, Touch(Location) will be called twice internally and only the location argument will be considered. See Also 
#### Reference
 Adapter Class DoubleClickWithoutBoundsCheck Overload Ranorex Namespace