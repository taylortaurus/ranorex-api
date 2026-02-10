# Adapter.Touch Method (Int32, Int32, Duration)

> **Summary:** Performs a touch action on the adapter with the specified location.


| | AdapterTouch Method (Int32, Int32, Duration) |
|---|---|

 
> **Summary:** Performs a touch action on the adapter with the specified location.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void Touch(
	int x,
	int y,
	Duration touchDuration
)Public Sub Touch ( 
	x As Integer,
	y As Integer,
	touchDuration As Duration
)
```

 
#### Parameters
 x Type: System Int32 
 X-Coordinate to touch within the element rectangle in pixels. If the value is greater than the width of the element the click will be performed outside the element. y Type: System Int32 
 Y-Coordinate to touch within the element rectangle in pixels. If the value is greater than the height of the element the click will be performed outside the element. touchDuration Type: Ranorex Duration 
 The duration between the down and up phase of the touch. See Also 
#### Reference
 Adapter Class Touch Overload Ranorex Namespace