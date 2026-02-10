# Mouse.Click Method (Element, MouseButtons, Location, Int32, Duration)

> **Summary:** Clicks at the specified location relative to the element with the specified mouse buttons the specified number of times.


| | MouseClick Method (Element, MouseButtons, Location, Int32, Duration) |
|---|---|

 
> **Summary:** Clicks at the specified location relative to the element with the specified mouse buttons the specified number of times .
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Click(
	Element element,
	MouseButtons buttons,
	Location location,
	int times,
	Duration moveTime
)Public Shared Sub Click ( 
	element As Element,
	buttons As MouseButtons,
	location As Location,
	times As Integer,
	moveTime As Duration
)
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to click. buttons Type: System.Windows.Forms MouseButtons 
 A bit-wise combination of MouseButtons values that specify the mouse buttons for this action. location Type: Ranorex Location 
 The location relative to the upper-left corner of the element to click on. times Type: System Int32 
 The number of times to click. moveTime Type: Ranorex Duration 
 The time after which the mouse should be at the specified position. See Also 
#### Reference
 Mouse Class Click Overload Ranorex Namespace