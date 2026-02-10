# Imaging.Processing.ConvertRgbToGrayscaleImage Method (Bitmap)

> **Summary:** Converts a color to a grayscale image (bitmap format Format8bppIndexed).


| | ImagingProcessingConvertRgbToGrayscaleImage Method (Bitmap) |
|---|---|

 
> **Summary:** Converts a color to a grayscale image (bitmap format [Format8bppIndexed](https://docs.microsoft.com/dotnet/api/system.drawing.imaging.pixelformat)).
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Bitmap ConvertRgbToGrayscaleImage(
	Bitmap input
)Public Shared Function ConvertRgbToGrayscaleImage ( 
	input As Bitmap
) As Bitmap
```

 
#### Parameters
 input Type: System.Drawing Bitmap 
 A color image. 
#### Return Value
 Type: Bitmap 
 A grayscale image. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If input is null . |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the input image cannot be converted to [Format24bppRgb](https://docs.microsoft.com/dotnet/api/system.drawing.imaging.pixelformat) pixel format (i.e. if it is no color image in a 32 bit format). |

 Remarks This method is equivalent to method ConvertRgbToGrayscaleImageY(Bitmap) . See Also 
#### Reference
 Imaging Processing Class ConvertRgbToGrayscaleImage Overload Ranorex Namespace