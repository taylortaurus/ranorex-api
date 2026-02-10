# Mouse.ScrollWheel Method (Double)

> **Summary:** Scrolls the mouse wheel.


| | MouseScrollWheel Method (Double) |
|---|---|

 
> **Summary:** Scrolls the mouse wheel.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void ScrollWheel(
	double lines
)Public Shared Sub ScrollWheel ( 
	lines As Double
)
```

 
#### Parameters
 lines Type: System Double 
 The number of lines to scroll. A positive value indicates that the wheel is rotated forward, away from the user; a negative value indicates that the wheel is rotated backward, toward the user. Remarks This method examines the values of MouseWheelScrollLines and MouseWheelScrollDelta to compute a value for the ScrollWheel(Int32) method. See Also 
#### Reference
 Mouse Class ScrollWheel Overload Ranorex Namespace