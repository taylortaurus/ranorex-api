# Imaging.Processing.ConvertRgbToGrayscaleImageBT709 Method

> **Summary:** Converts a color to a grayscale image (bitmap format Format8bppIndexed) using color component coefficients specified by the ITU-R Recommendation BT.709: { 0.2126, 0.7152, 0.0722 }.


| | ImagingProcessingConvertRgbToGrayscaleImageBT709 Method |
|---|---|

 
> **Summary:** Converts a color to a grayscale image (bitmap format [Format8bppIndexed](https://docs.microsoft.com/dotnet/api/system.drawing.imaging.pixelformat)) using color component coefficients specified by the ITU-R Recommendation BT.709: { 0.2126, 0.7152, 0.0722 }.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Bitmap ConvertRgbToGrayscaleImageBT709(
	Bitmap input
)Public Shared Function ConvertRgbToGrayscaleImageBT709 ( 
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

 See Also 
#### Reference
 Imaging Processing Class Ranorex Namespace