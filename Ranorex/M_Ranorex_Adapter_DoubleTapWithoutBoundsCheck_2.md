# Adapter.DoubleTapWithoutBoundsCheck Method (Int32, Int32)

> **Summary:** Performs a double tap action on the adapter with the specified location, without reporting a warning if the location is outside the element.


| | AdapterDoubleTapWithoutBoundsCheck Method (Int32, Int32) |
|---|---|

 
> **Summary:** Performs a double tap action on the adapter with the specified location, without reporting a warning if the location is outside the element.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void DoubleTapWithoutBoundsCheck(
	int x,
	int y
)Public Sub DoubleTapWithoutBoundsCheck ( 
	x As Integer,
	y As Integer
)
```

 
#### Parameters
 x Type: System Int32 
 X-Coordinate to click within the element rectangle in pixels. If the value is greater than the width of the element the touch will be performed outside the element. y Type: System Int32 
 Y-Coordinate to click within the element rectangle in pixels. If the value is greater than the height of the element the touch will be performed outside the element. See Also 
#### Reference
 Adapter Class DoubleTapWithoutBoundsCheck Overload Ranorex Namespace