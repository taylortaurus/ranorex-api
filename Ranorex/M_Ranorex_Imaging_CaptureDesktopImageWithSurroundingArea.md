# Imaging.CaptureDesktopImageWithSurroundingArea Method

> **Summary:** Captures an image of the of the element and its surrounding area from the desktop.


| | ImagingCaptureDesktopImageWithSurroundingArea Method |
|---|---|

 
> **Summary:** Captures an image of the of the element and its surrounding area from the desktop.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Bitmap CaptureDesktopImageWithSurroundingArea(
	Element element,
	Nullable<Point> mousePoint,
	Color highlightColor
)Public Shared Function CaptureDesktopImageWithSurroundingArea ( 
	element As Element,
	mousePoint As Nullable(Of Point),
	highlightColor As Color
) As Bitmap
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to capture within its periphery. mousePoint Type: System Nullable Point 
 A point specifying the screen coordinates of the current mouse cursor or null in order not to capture the mouse cursor. highlightColor Type: System.Drawing Color 
 The color used to highlight the element within its surrounding area or Empty to not highlight the element. 
#### Return Value
 Type: Bitmap 
 The captured image. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | element is a null reference. |

 See Also 
#### Reference
 Imaging Class Ranorex Namespace