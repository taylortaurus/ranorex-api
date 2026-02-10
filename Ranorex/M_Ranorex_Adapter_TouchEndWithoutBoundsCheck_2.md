# Adapter.TouchEndWithoutBoundsCheck Method (Double, Double)

> **Summary:** Finishes a multi touch operation on the adapter, without reporting a warning if the location is outside the element.


| | AdapterTouchEndWithoutBoundsCheck Method (Double, Double) |
|---|---|

 
> **Summary:** Finishes a multi touch operation on the adapter, without reporting a warning if the location is outside the element.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void TouchEndWithoutBoundsCheck(
	double x,
	double y
)Public Sub TouchEndWithoutBoundsCheck ( 
	x As Double,
	y As Double
)
```

 
#### Parameters
 x Type: System Double 
 X-Coordinate to click within the element rectangle as percentage (1.0 = 100%). If the value is greater than 1.0 the click will be performed outside the element. y Type: System Double 
 Y-Coordinate to click within the element rectangle as percentage (1.0 = 100%). If the value is greater than 1.0 the click will be performed the element. See Also 
#### Reference
 Adapter Class TouchEndWithoutBoundsCheck Overload Ranorex Namespace Adapter TouchStart(Location)