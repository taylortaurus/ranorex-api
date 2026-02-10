# Imaging.Processing.DetectEdgesLaplace Method (Bitmap, Boolean, Int32)

> **Summary:** Converts the input images to a grayscale image that contains object edges from the input image using a Laplace filter kernel, optionally scaling grayscale values in the output image.


| | ImagingProcessingDetectEdgesLaplace Method (Bitmap, Boolean, Int32) |
|---|---|

 
> **Summary:** Converts the input images to a grayscale image that contains object edges from the input image using a Laplace filter kernel, optionally scaling grayscale values in the output image.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Bitmap DetectEdgesLaplace(
	Bitmap input,
	bool scale,
	out int margin
)Public Shared Function DetectEdgesLaplace ( 
	input As Bitmap,
	scale As Boolean,
	<OutAttribute> ByRef margin As Integer
) As Bitmap
```

 
#### Parameters
 input Type: System.Drawing Bitmap 
 An image. scale Type: System Boolean 
 If true , the FilterScaled(Bitmap, Int32 ) method is used to filter the input image; otherwise the Filter(Bitmap, Int32 ) method is used. margin Type: System Int32 
 When this method returns, contains an integer that specifies the pixel margin in the output image that has not been written to because of the filter size. 
#### Return Value
 Type: Bitmap 
 A grayscale image containing object edges. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If input is null . |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the input image is not a grayscale image and cannot be converted to [Format24bppRgb](https://docs.microsoft.com/dotnet/api/system.drawing.imaging.pixelformat) pixel format (i.e. if it is no color image in a 32 bit format). |

 Remarks By default the LaplaceKernel5x5 is used as the filter kernel, unless the image with or height is smaller than 5 pixels; in that case the LaplaceKernel3x3 is used instead. See Also 
#### Reference
 Imaging Processing Class DetectEdgesLaplace Overload Ranorex Namespace