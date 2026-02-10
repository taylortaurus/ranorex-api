# Touch.LongTouch Method (Element, Int32, Int32, Duration)

> **Summary:** Performs a long touch action on the adapter with the specified location.


| | TouchLongTouch Method (Element, Int32, Int32, Duration) |
|---|---|

 
> **Summary:** Performs a long touch action on the adapter with the specified location.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void LongTouch(
	Element element,
	int x,
	int y,
	Duration longTouchDuration
)Public Shared Sub LongTouch ( 
	element As Element,
	x As Integer,
	y As Integer,
	longTouchDuration As Duration
)
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to perform the Touch action on. x Type: System Int32 
 X-Coordinate to click within the element rectangle in pixels. If the value is greater than the width of the element the touch will be performed outside the element. y Type: System Int32 
 Y-Coordinate to click within the element rectangle in pixels. If the value is greater than the height of the element the touch will be performed outside the element. longTouchDuration Type: Ranorex Duration 
 The timespan between the down and up event of the touch. See Also 
#### Reference
 Touch Class LongTouch Overload Ranorex Namespace