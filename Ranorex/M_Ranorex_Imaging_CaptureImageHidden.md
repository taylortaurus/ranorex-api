# Imaging.CaptureImageHidden Method (Element)

> **Summary:** Captures an image of the element even if it is hidden by other elements.


| | ImagingCaptureImageHidden Method (Element) |
|---|---|

 
> **Summary:** Captures an image of the element even if it is hidden by other elements.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Bitmap CaptureImageHidden(
	Element element
)Public Shared Function CaptureImageHidden ( 
	element As Element
) As Bitmap
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to capture. 
#### Return Value
 Type: Bitmap 
 The captured image. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | element is a null reference. |

 See Also 
#### Reference
 Imaging Class CaptureImageHidden Overload Ranorex Namespace