# Mouse.Click Method (Int32, Int32, MouseButtons, Int32, Duration)

> **Summary:** Clicks at point with the specified mouse buttons the specified number of times.


| | MouseClick Method (Int32, Int32, MouseButtons, Int32, Duration) |
|---|---|

 
> **Summary:** Clicks at point with the specified mouse buttons the specified number of times .
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Click(
	int x,
	int y,
	MouseButtons buttons,
	int times,
	Duration moveTime
)Public Shared Sub Click ( 
	x As Integer,
	y As Integer,
	buttons As MouseButtons,
	times As Integer,
	moveTime As Duration
)
```

 
#### Parameters
 x Type: System Int32 
 The x screen coordinate (pixels) of the point to click on. y Type: System Int32 
 The y screen coordinate (pixels) of the point to click on. buttons Type: System.Windows.Forms MouseButtons 
 A bit-wise combination of MouseButtons values that specify the mouse buttons for this action. times Type: System Int32 
 The number of times to click. moveTime Type: Ranorex Duration 
 The time after which the mouse should be at the specified position. See Also 
#### Reference
 Mouse Class Click Overload Ranorex Namespace