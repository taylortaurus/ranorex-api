# Imaging.CaptureImage Method (Element, Int32, Boolean)

> **Summary:** Captures an image of an element.


| | ImagingCaptureImage Method (Element, Int32, Boolean) |
|---|---|

 
> **Summary:** Captures an image of an element.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Bitmap CaptureImage(
	Element element,
	int delay,
	bool ensureVisible
)Public Shared Function CaptureImage ( 
	element As Element,
	delay As Integer,
	ensureVisible As Boolean
) As Bitmap
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to capture. delay Type: System Int32 
 Capture wait delay. ensureVisible Type: System Boolean 
 If true, the element is made visible before any capturing is done. 
#### Return Value
 Type: Bitmap 
 The captured image. Remarks Note that the element must be visible to capture a useful image. See Also 
#### Reference
 Imaging Class CaptureImage Overload Ranorex Namespace