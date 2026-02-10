# Touch.TouchMove Method (Element, Int32, Int32, Int32)

> **Summary:** Performs a touch move action on the adapter. This adds a move to the specified location with cursor pressed.


| | TouchTouchMove Method (Element, Int32, Int32, Int32) |
|---|---|

 
> **Summary:** Performs a touch move action on the adapter. This adds a move to the specified location with cursor pressed.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void TouchMove(
	Element element,
	int pointer,
	int x,
	int y
)Public Shared Sub TouchMove ( 
	element As Element,
	pointer As Integer,
	x As Integer,
	y As Integer
)
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to perform the Touch action on. pointer Type: System Int32 
 The pointer identifier to use, with zero being the default pointer. x Type: System Int32 
 X-Coordinate to click within the element rectangle in pixels. If the value is greater than the width of the element the touch will be performed outside the element. y Type: System Int32 
 Y-Coordinate to click within the element rectangle in pixels. If the value is greater than the height of the element the touch will be performed outside the element. See Also 
#### Reference
 Touch Class TouchMove Overload Ranorex Namespace Touch TouchStart(Element, Int32, Int32, Int32)