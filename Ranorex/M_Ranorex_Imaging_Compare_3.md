# Imaging.Compare Method (Bitmap, Bitmap, Double)

> **Summary:** Compares imageA and imageB and returns whether their similarity is greater than or equal to similarity.


| | ImagingCompare Method (Bitmap, Bitmap, Double) |
|---|---|

 
> **Summary:** Compares imageA and imageB and returns whether their similarity is greater than or equal to similarity .
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool Compare(
	Bitmap imageA,
	Bitmap imageB,
	double similarity
)Public Shared Function Compare ( 
	imageA As Bitmap,
	imageB As Bitmap,
	similarity As Double
) As Boolean
```

 
#### Parameters
 imageA Type: System.Drawing Bitmap 
 The first image. imageB Type: System.Drawing Bitmap 
 The second image. similarity Type: System Double 
 The minimum similarity of the two images in order to return true . 
#### Return Value
 Type: Boolean 
 True if the similarity of the two images is greater than or equal to similarity . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If imageA is null . |
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If imageB is null . |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the bitmap format of the imageB cannot be converted to that of the imageA . |

 Remarks False will be returned if the two images do not have the same size. If similarity is smaller than or equal to zero, true is returned. See Also 
#### Reference
 Imaging Class Compare Overload Ranorex Namespace