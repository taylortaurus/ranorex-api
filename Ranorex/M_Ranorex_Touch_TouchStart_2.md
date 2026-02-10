# Touch.TouchStart Method (Element, Int32, Double, Double)

> **Summary:** Begins a multi touch operation on the adapter. Multi touch operations can be used to compose more complex touch gestures. E.g. a swipe from left to right could be composed in the following way: Copyadapter.TouchStart(Location.Left); adapter.TouchEnd(Location.Right); Useful multitouch operations always have the form 1 TouchStart0-N TouchMove1 TouchEnd


| | TouchTouchStart Method (Element, Int32, Double, Double) |
|---|---|

 
> **Summary:** Begins a multi touch operation on the adapter. Multi touch operations can be used to compose more complex touch gestures. E.g. a swipe from left to right could be composed in the following way: [Copy](#) adapter.TouchStart(Location.Left); adapter.TouchEnd(Location.Right); Useful multitouch operations always have the form 1 TouchStart 0-N TouchMove 1 TouchEnd
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void TouchStart(
	Element element,
	int pointer,
	double x,
	double y
)Public Shared Sub TouchStart ( 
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
 Touch Class TouchStart Overload Ranorex Namespace