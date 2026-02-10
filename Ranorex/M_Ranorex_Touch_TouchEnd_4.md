# Touch.TouchEnd Method (Element, Int32, Double, Double)

> **Summary:** Finishes a multi touch operation on the adapter.


| | TouchTouchEnd Method (Element, Int32, Double, Double) |
|---|---|

 
> **Summary:** Finishes a multi touch operation on the adapter.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void TouchEnd(
	Element element,
	int pointer,
	double x,
	double y
)Public Shared Sub TouchEnd ( 
	element As Element,
	pointer As Integer,
	x As Double,
	y As Double
)
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to perform the Touch action on. pointer Type: System Int32 
 The pointer identifier to use, with zero being the default pointer. x Type: System Double 
 X-Coordinate to click within the element rectangle as percentage (1.0 = 100%). If the value is greater than 1.0 the click will be performed outside the element. y Type: System Double 
 Y-Coordinate to click within the element rectangle as percentage (1.0 = 100%). If the value is greater than 1.0 the click will be performed the element. See Also 
#### Reference
 Touch Class TouchEnd Overload Ranorex Namespace Touch TouchStart(Element, Int32, Double, Double)