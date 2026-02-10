# Touch.Tap Method (Element, Double, Double, Duration)

> **Summary:** Performs a touch action on the adapter with the specified location.


| | TouchTap Method (Element, Double, Double, Duration) |
|---|---|

 
> **Summary:** Performs a touch action on the adapter with the specified location.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Tap(
	Element element,
	double x,
	double y,
	Duration touchDuration
)Public Shared Sub Tap ( 
	element As Element,
	x As Double,
	y As Double,
	touchDuration As Duration
)
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to perform the Touch action on. x Type: System Double 
 X-Coordinate to click within the element rectangle as percentage (1.0 = 100%). If the value is greater than 1.0 the touch will be performed outside the element. y Type: System Double 
 Y-Coordinate to click within the element rectangle as percentage (1.0 = 100%). If the value is greater than 1.0 the touch will be performed the element. touchDuration Type: Ranorex Duration 
 The duration between the down and up phase of the touch. See Also 
#### Reference
 Touch Class Tap Overload Ranorex Namespace