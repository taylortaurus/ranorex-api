# Mouse.DoubleClick Method (Point, MouseButtons, Duration)

> **Summary:** DoubleClicks at point with the specified mouse buttons.


| | MouseDoubleClick Method (Point, MouseButtons, Duration) |
|---|---|

 
> **Summary:** DoubleClicks at point with the specified mouse buttons.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void DoubleClick(
	Point point,
	MouseButtons buttons,
	Duration moveTime
)Public Shared Sub DoubleClick ( 
	point As Point,
	buttons As MouseButtons,
	moveTime As Duration
)
```

 
#### Parameters
 point Type: System.Drawing Point 
 The point to click on in screen coordinates (pixels). buttons Type: System.Windows.Forms MouseButtons 
 A bit-wise combination of MouseButtons values that specify the mouse buttons for this action. moveTime Type: Ranorex Duration 
 The time after which the mouse should be at the specified position. See Also 
#### Reference
 Mouse Class DoubleClick Overload Ranorex Namespace