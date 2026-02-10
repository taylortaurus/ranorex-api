# Touch.DoubleTap Method (Element, Int32, Int32)

> **Summary:** Performs a double tap action on the adapter with the specified location.


| | TouchDoubleTap Method (Element, Int32, Int32) |
|---|---|

 
> **Summary:** Performs a double tap action on the adapter with the specified location.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void DoubleTap(
	Element element,
	int x,
	int y
)Public Shared Sub DoubleTap ( 
	element As Element,
	x As Integer,
	y As Integer
)
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to perform the Double Tap action on. x Type: System Int32 
 X-Coordinate to tap within the element rectangle in pixels. If the value is greater than the width of the element the touch will be performed outside the element. y Type: System Int32 
 Y-Coordinate to tap within the element rectangle in pixels. If the value is greater than the height of the element the touch will be performed outside the element. See Also 
#### Reference
 Touch Class DoubleTap Overload Ranorex Namespace