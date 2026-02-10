# Mouse.Click Method (Point, MouseButtons, Int32, Duration)

> **Summary:** Clicks at point with the specified mouse buttons the specified number of times.


| | MouseClick Method (Point, MouseButtons, Int32, Duration) |
|---|---|

 
> **Summary:** Clicks at point with the specified mouse buttons the specified number of times .
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Click(
	Point point,
	MouseButtons buttons,
	int times,
	Duration moveTime
)Public Shared Sub Click ( 
	point As Point,
	buttons As MouseButtons,
	times As Integer,
	moveTime As Duration
)
```

 
#### Parameters
 point Type: System.Drawing Point 
 The point to click on in screen coordinates (pixels). buttons Type: System.Windows.Forms MouseButtons 
 A bit-wise combination of MouseButtons values that specify the mouse buttons for this action. times Type: System Int32 
 The number of times to click. moveTime Type: Ranorex Duration 
 The time after which the mouse should be at the specified position. See Also 
#### Reference
 Mouse Class Click Overload Ranorex Namespace