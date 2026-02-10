# Imaging.Processing.Threshold Method

> **Summary:** Converts the input image to a black/white image (i.e. an image that contains only two different colors) using the specified threshold value.


| | ImagingProcessingThreshold Method |
|---|---|

 
> **Summary:** Converts the input image to a black/white image (i.e. an image that contains only two different colors) using the specified threshold value.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Bitmap Threshold(
	Bitmap input,
	byte threshold
)Public Shared Function Threshold ( 
	input As Bitmap,
	threshold As Byte
) As Bitmap
```

 
#### Parameters
 input Type: System.Drawing Bitmap 
 An image. threshold Type: System Byte 
 The threshold value that decides whether an output pixel is colored black or white. If the input value is smaller than the threshold, the output pixel is colored black, otherwise white. 
#### Return Value
 Type: Bitmap 
 A grayscale image that contains only black and white pixels. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If input is null . |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the input image is not a grayscale image and cannot be converted to [Format24bppRgb](https://docs.microsoft.com/dotnet/api/system.drawing.imaging.pixelformat) pixel format (i.e. if it is no color image in a 32 bit format). |

 Remarks If the image is not a grayscale image, it will be converted using the ConvertRgbToGrayscaleImage(Bitmap) method. See Also 
#### Reference
 Imaging Processing Class Ranorex Namespace