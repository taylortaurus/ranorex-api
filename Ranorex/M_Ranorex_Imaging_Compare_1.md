# Imaging.Compare Method (Bitmap, Bitmap)

> **Summary:** Compares imageA and imageB and returns their similarity.


| | ImagingCompare Method (Bitmap, Bitmap) |
|---|---|

 
> **Summary:** Compares imageA and imageB and returns their similarity.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static double Compare(
	Bitmap imageA,
	Bitmap imageB
)Public Shared Function Compare ( 
	imageA As Bitmap,
	imageB As Bitmap
) As Double
```

 
#### Parameters
 imageA Type: System.Drawing Bitmap 
 The first image. imageB Type: System.Drawing Bitmap 
 The second image. 
#### Return Value
 Type: Double 
 The similarity of the two images. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If imageA is null . |
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If imageB is null . |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the bitmap format of the imageB cannot be converted to that of the imageA . |

 Remarks A similarity of zero will be returned if the two images do not have the same size. No preprocessing or clipping is done on the specified images. See Also 
#### Reference
 Imaging Class Compare Overload Ranorex Namespace