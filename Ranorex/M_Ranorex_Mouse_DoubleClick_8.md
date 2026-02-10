# Mouse.DoubleClick Method (Element, MouseButtons, Location, Duration)

> **Summary:** DoubleClicks on the element with the specified mouse buttons at a given location.


| | MouseDoubleClick Method (Element, MouseButtons, Location, Duration) |
|---|---|

 
> **Summary:** DoubleClicks on the element with the specified mouse buttons at a given location.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void DoubleClick(
	Element element,
	MouseButtons buttons,
	Location location,
	Duration moveTime
)Public Shared Sub DoubleClick ( 
	element As Element,
	buttons As MouseButtons,
	location As Location,
	moveTime As Duration
)
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to click. buttons Type: System.Windows.Forms MouseButtons 
 A bit-wise combination of MouseButtons values that specify the mouse buttons for this action. location Type: Ranorex Location 
 The location to click at. moveTime Type: Ranorex Duration 
 The time after which the mouse should be at the specified position. See Also 
#### Reference
 Mouse Class DoubleClick Overload Ranorex Namespace