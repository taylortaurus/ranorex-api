# Adapter.TouchMove Method (Double, Double, Duration)

> **Summary:** Performs a touch move action on the adapter. This adds a move to the specified location with finger/mouse pressed.


| | AdapterTouchMove Method (Double, Double, Duration) |
|---|---|

 
> **Summary:** Performs a touch move action on the adapter. This adds a move to the specified location with finger/mouse pressed.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void TouchMove(
	double x,
	double y,
	Duration moveTime
)Public Sub TouchMove ( 
	x As Double,
	y As Double,
	moveTime As Duration
)
```

 
#### Parameters
 x Type: System Double 
 X-Coordinate to click within the element rectangle as percentage (1.0 = 100%). If the value is greater than 1.0 the click will be performed outside the element. y Type: System Double 
 Y-Coordinate to click within the element rectangle as percentage (1.0 = 100%). If the value is greater than 1.0 the click will be performed the element. moveTime Type: Ranorex Duration 
 The timespan between the first and the second position update of the event. See Also 
#### Reference
 Adapter Class TouchMove Overload Ranorex Namespace Adapter TouchStart(Double, Double)