# Imaging.CaptureImageHidden Method (IntPtr)

> **Summary:** Captures an image of the window even if it is hidden by other windows.


| | ImagingCaptureImageHidden Method (IntPtr) |
|---|---|

 
> **Summary:** Captures an image of the window even if it is hidden by other windows.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Bitmap CaptureImageHidden(
	IntPtr handle
)Public Shared Function CaptureImageHidden ( 
	handle As IntPtr
) As Bitmap
```

 
#### Parameters
 handle Type: System IntPtr 
 The handle of the window to capture. 
#### Return Value
 Type: Bitmap 
 The captured image or null if capturing a hidden image fails. Remarks This methods does not consider the UseDesktopImageCapture property. See Also 
#### Reference
 Imaging Class CaptureImageHidden Overload Ranorex Namespace