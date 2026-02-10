# Imaging.Processing.DetectEdgesSobel Method

> **Summary:** Converts the input images to a grayscale image that contains object edges from the input image using the Sobel filtering algorithm.


| | ImagingProcessingDetectEdgesSobel Method |
|---|---|

 
> **Summary:** Converts the input images to a grayscale image that contains object edges from the input image using the Sobel filtering algorithm.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Bitmap DetectEdgesSobel(
	Bitmap input
)Public Shared Function DetectEdgesSobel ( 
	input As Bitmap
) As Bitmap
```

 
#### Parameters
 input Type: System.Drawing Bitmap 
 An image. 
#### Return Value
 Type: Bitmap 
 A grayscale image containing object edges. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If input is null . |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the input image is not a grayscale image and cannot be converted to [Format24bppRgb](https://docs.microsoft.com/dotnet/api/system.drawing.imaging.pixelformat) pixel format (i.e. if it is no color image in a 32 bit format). |

 See Also 
#### Reference
 Imaging Processing Class Ranorex Namespace