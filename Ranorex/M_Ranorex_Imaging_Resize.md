# Imaging.Resize Method (Bitmap, Double)

> **Summary:** Resizes the input image.


| | ImagingResize Method (Bitmap, Double) |
|---|---|

 
> **Summary:** Resizes the input image.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Bitmap Resize(
	Bitmap input,
	double factor
)Public Shared Function Resize ( 
	input As Bitmap,
	factor As Double
) As Bitmap
```

 
#### Parameters
 input Type: System.Drawing Bitmap 
 An image. factor Type: System Double 
 The factor by which the image should be resized. 
#### Return Value
 Type: Bitmap 
 The resized image. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If input is null. |
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | If width or height of the output image are not positive. |

 See Also 
#### Reference
 Imaging Class Resize Overload Ranorex Namespace