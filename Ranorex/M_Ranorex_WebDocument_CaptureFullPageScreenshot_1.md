# WebDocument.CaptureFullPageScreenshot Method (Int32, Double, Int32, WebDocument.CapturePageFlags, Action(WebDocument, Int32, Int32))

> **Summary:** Captures a full page screen-shot of the WebDocument.


| | WebDocumentCaptureFullPageScreenshot Method (Int32, Double, Int32, WebDocumentCapturePageFlags, ActionWebDocument, Int32, Int32) |
|---|---|

 
> **Summary:** Captures a full page screen-shot of the WebDocument.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Web (in Ranorex.Plugin.Web.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Bitmap CaptureFullPageScreenshot(
	int redrawRetries,
	double compareThreshold,
	int compareDelay,
	WebDocumentCapturePageFlags flags = WebDocumentCapturePageFlags.None,
	Action<WebDocument, int, int> onBeforeScrollCallback = null
)Public Function CaptureFullPageScreenshot ( 
	redrawRetries As Integer,
	compareThreshold As Double,
	compareDelay As Integer,
	Optional flags As WebDocumentCapturePageFlags = WebDocumentCapturePageFlags.None,
	Optional onBeforeScrollCallback As Action(Of WebDocument, Integer, Integer) = Nothing
) As Bitmap
```

 
#### Parameters
 redrawRetries Type: System Int32 
 Number of internal redraw retries. compareThreshold Type: System Double 
 The compare threshold for scroll/redraw detection. compareDelay Type: System Int32 
 The internal compare delay for scroll/redraw detection. flags (Optional) Type: Ranorex WebDocument CapturePageFlags 
 Flags controlling the behavior of the capture operation. onBeforeScrollCallback (Optional) Type: System Action WebDocument , Int32 , Int32 
 An optional callback which is called before the page is scrolled while capturing. 
#### Return Value
 Type: Bitmap 
 A bitmap with the full page screen-shot. Remarks The CSS modification flags are currently experimental. See Also 
#### Reference
 WebDocument Class CaptureFullPageScreenshot Overload Ranorex Namespace