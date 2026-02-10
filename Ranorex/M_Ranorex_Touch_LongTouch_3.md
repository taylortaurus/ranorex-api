# Touch.LongTouch Method (Element, Double, Double, Duration)

> **Summary:** Performs a long touch action on the adapter with the specified location.


| | TouchLongTouch Method (Element, Double, Double, Duration) |
|---|---|

 
> **Summary:** Performs a long touch action on the adapter with the specified location.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void LongTouch(
	Element element,
	double x,
	double y,
	Duration longTouchDuration
)Public Shared Sub LongTouch ( 
	element As Element,
	x As Double,
	y As Double,
	longTouchDuration As Duration
)
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to perform the Touch action on. x Type: System Double 
 X-Coordinate to click within the element rectangle as percentage (1.0 = 100%). If the value is greater than 1.0 the click will be performed outside the element. y Type: System Double 
 Y-Coordinate to click within the element rectangle as percentage (1.0 = 100%). If the value is greater than 1.0 the click will be performed the element. longTouchDuration Type: Ranorex Duration 
 The timespan between the down and up event of the touch. See Also 
#### Reference
 Touch Class LongTouch Overload Ranorex Namespace