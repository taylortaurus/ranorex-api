# Imaging.Compare Method (Bitmap, Bitmap, Imaging.FindOptions)

> **Summary:** Compares image and feature and returns whether their similarity is greater than or equal to the value specified by options.Similarity.


| | ImagingCompare Method (Bitmap, Bitmap, ImagingFindOptions) |
|---|---|

 
> **Summary:** Compares image and feature and returns whether their similarity is greater than or equal to the value specified by options .[Similarity](P_Ranorex_Imaging_FindOptions_Similarity.md).
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool Compare(
	Bitmap image,
	Bitmap feature,
	ImagingFindOptions options
)Public Shared Function Compare ( 
	image As Bitmap,
	feature As Bitmap,
	options As ImagingFindOptions
) As Boolean
```

 
#### Parameters
 image Type: System.Drawing Bitmap 
 The first image. feature Type: System.Drawing Bitmap 
 The second image. options Type: Ranorex Imaging FindOptions 
 The options for the image comparison. The Preprocessing options are applied to both images, the Clipping rectangle only to image . The Similarity defines the minimum similarity the images need to have. 
#### Return Value
 Type: Boolean 
 True if the similarity of the two (preprocessed) images is greater than or equal to options . Similarity . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If image is null . |
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If feature is null . |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the bitmap format of the feature cannot be converted to that of the image . |

 Remarks False will be returned if the two images (after clipping image using the rectangle value of options . Clipping ) do not have the same size. See Also 
#### Reference
 Imaging Class Compare Overload Ranorex Namespace