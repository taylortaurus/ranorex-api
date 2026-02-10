# Imaging.Processing.FilterScaled Method

> **Summary:** Creates a new grayscale image by applying the specified filter kernel on the input image. The grayscale values in the output image are scaled to avoid cropping, i.e. so that no output value is smaller than zero or greather than 255.


| | ImagingProcessingFilterScaled Method |
|---|---|

 
> **Summary:** Creates a new grayscale image by applying the specified filter kernel on the input image. The grayscale values in the output image are scaled to avoid cropping, i.e. so that no output value is smaller than zero or greather than 255.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Bitmap FilterScaled(
	Bitmap input,
	int[,] filterKernel
)Public Shared Function FilterScaled ( 
	input As Bitmap,
	filterKernel As Integer(,)
) As Bitmap
```

 
#### Parameters
 input Type: System.Drawing Bitmap 
 An image. filterKernel Type: System Int32 
 The filter kernel used to filter the input image. 
#### Return Value
 Type: Bitmap 
 A grayscale image filtered by the specified filter kernel. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If input is null . |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the input image is not a grayscale image and cannot be converted to [Format24bppRgb](https://docs.microsoft.com/dotnet/api/system.drawing.imaging.pixelformat) pixel format (i.e. if it is no color image in a 32 bit format). |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If filterKernel is not a 3x3 or 5x5 filter kernel. |

 See Also 
#### Reference
 Imaging Processing Class Ranorex Namespace