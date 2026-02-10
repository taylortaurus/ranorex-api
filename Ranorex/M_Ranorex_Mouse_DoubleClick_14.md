# Mouse.DoubleClick Method (MouseButtons, Duration)

> **Summary:** DoubleClicks the specified mouse buttons.


| | MouseDoubleClick Method (MouseButtons, Duration) |
|---|---|

 
> **Summary:** DoubleClicks the specified mouse buttons.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void DoubleClick(
	MouseButtons buttons,
	Duration clickTime
)Public Shared Sub DoubleClick ( 
	buttons As MouseButtons,
	clickTime As Duration
)
```

 
#### Parameters
 buttons Type: System.Windows.Forms MouseButtons 
 A bit-wise combination of MouseButtons values that specify the mouse buttons for this action. clickTime Type: Ranorex Duration 
 The time of a mouse click, i.e. the time elapsed between the mouse button being pressed ( Down event) and released again ( Up event). See Also 
#### Reference
 Mouse Class DoubleClick Overload Ranorex Namespace