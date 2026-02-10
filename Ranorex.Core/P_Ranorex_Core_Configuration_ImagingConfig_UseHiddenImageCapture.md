# Configuration.ImagingConfig.UseHiddenImageCapture Property

> **Summary:** Gets or sets a value indicating whether CaptureImageHidden(Element) should be used by CaptureImageAuto(Element) (if possible).


| | ConfigurationImagingConfigUseHiddenImageCapture Property |
|---|---|

 
> **Summary:** Gets or sets a value indicating whether [CaptureImageHidden(Element)](../Ranorex/M_Ranorex_Imaging_CaptureImageHidden.md) should be used by [CaptureImageAuto(Element)](../Ranorex/M_Ranorex_Imaging_CaptureImageAuto.md) (if possible).
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic bool UseHiddenImageCapture { get; set; }Public Property UseHiddenImageCapture As Boolean
	Get
	Set
```

 
#### Property Value
 Type: Boolean 
 A value indicating if hidden screenshot capturing should be used. Remarks Hidden image capturing tries to capture screenshots without making the element visible before. This might not work for every control, try disabling this option if you have problems capturing screenshots. See Also 
#### Reference
 Configuration ImagingConfig Class Ranorex.Core Namespace