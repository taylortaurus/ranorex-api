# Imaging.CaptureImageAuto Method (Element, Boolean)

> **Summary:** Captures an image of the element even if it is hidden by other elements. If this does not succeed, the visible portion of the element is captured using a screenshot.


| | ImagingCaptureImageAuto Method (Element, Boolean) |
|---|---|

 
> **Summary:** Captures an image of the element even if it is hidden by other elements. If this does not succeed, the visible portion of the element is captured using a screenshot.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Bitmap CaptureImageAuto(
	Element element,
	bool ensureVisibleIfNeeded
)Public Shared Function CaptureImageAuto ( 
	element As Element,
	ensureVisibleIfNeeded As Boolean
) As Bitmap
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to capture. ensureVisibleIfNeeded Type: System Boolean 
 If capturing the image hidden does not succeed, this value specified if the element should be made visible before capturing the screenshot. 
#### Return Value
 Type: Bitmap 
 The captured image. See Also 
#### Reference
 Imaging Class CaptureImageAuto Overload Ranorex Namespace