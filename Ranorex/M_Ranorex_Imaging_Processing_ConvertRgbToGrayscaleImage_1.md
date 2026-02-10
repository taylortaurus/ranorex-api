# Imaging.Processing.ConvertRgbToGrayscaleImage Method (Bitmap, Double, Double, Double)

> **Summary:** Converts a color to a grayscale image (bitmap format Format8bppIndexed) by calculating grayscale values according to the specified color component coefficients.


| | ImagingProcessingConvertRgbToGrayscaleImage Method (Bitmap, Double, Double, Double) |
|---|---|

 
> **Summary:** Converts a color to a grayscale image (bitmap format [Format8bppIndexed](https://docs.microsoft.com/dotnet/api/system.drawing.imaging.pixelformat)) by calculating grayscale values according to the specified color component coefficients.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Bitmap ConvertRgbToGrayscaleImage(
	Bitmap input,
	double coeffR,
	double coeffG,
	double coeffB
)Public Shared Function ConvertRgbToGrayscaleImage ( 
	input As Bitmap,
	coeffR As Double,
	coeffG As Double,
	coeffB As Double
) As Bitmap
```

 
#### Parameters
 input Type: System.Drawing Bitmap 
 A color image. coeffR Type: System Double 
 The coefficient for the red color component. coeffG Type: System Double 
 The coefficient for the green color component. coeffB Type: System Double 
 The coefficient for the blue color component. 
#### Return Value
 Type: Bitmap 
 A grayscale image. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If input is null . |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the input image cannot be converted to [Format24bppRgb](https://docs.microsoft.com/dotnet/api/system.drawing.imaging.pixelformat) pixel format (i.e. if it is no color image in a 32 bit format). |

 See Also 
#### Reference
 Imaging Processing Class ConvertRgbToGrayscaleImage Overload Ranorex Namespace