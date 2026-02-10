# WebDocument.CaptureFullPageScreenshot Method (WebDocument.CapturePageFlags)

> **Summary:** Captures a full page screen shot of the WebDocument.


| | WebDocumentCaptureFullPageScreenshot Method (WebDocumentCapturePageFlags) |
|---|---|

 
> **Summary:** Captures a full page screen shot of the WebDocument.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Web (in Ranorex.Plugin.Web.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Bitmap CaptureFullPageScreenshot(
	WebDocumentCapturePageFlags flags = WebDocumentCapturePageFlags.None
)Public Function CaptureFullPageScreenshot ( 
	Optional flags As WebDocumentCapturePageFlags = WebDocumentCapturePageFlags.None
) As Bitmap
```

 
#### Parameters
 flags (Optional) Type: Ranorex WebDocument CapturePageFlags 
 Flags controlling the behavior of the capture operation. 
#### Return Value
 Type: Bitmap 
 A bitmap with the full page screen-shot. Remarks Uses default values for redrawRetries (5), compareThreshold( .999) and compareDelay (500). The CSS modification flags are currently experimental. See Also 
#### Reference
 WebDocument Class CaptureFullPageScreenshot Overload Ranorex Namespace