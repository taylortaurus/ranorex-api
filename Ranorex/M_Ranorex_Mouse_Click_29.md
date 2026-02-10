# Mouse.Click Method (MouseButtons, Int32, Duration)

> **Summary:** Clicks the specified mouse buttons the specified number of times.


| | MouseClick Method (MouseButtons, Int32, Duration) |
|---|---|

 
> **Summary:** Clicks the specified mouse buttons the specified number of times .
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Click(
	MouseButtons buttons,
	int times,
	Duration clickTime
)Public Shared Sub Click ( 
	buttons As MouseButtons,
	times As Integer,
	clickTime As Duration
)
```

 
#### Parameters
 buttons Type: System.Windows.Forms MouseButtons 
 A bit-wise combination of MouseButtons values that specify the mouse buttons for this action. times Type: System Int32 
 The number of times to click. clickTime Type: Ranorex Duration 
 The time of a mouse click, i.e. the time elapsed between the mouse button being pressed ( Down event) and released again ( Up event). See Also 
#### Reference
 Mouse Class Click Overload Ranorex Namespace