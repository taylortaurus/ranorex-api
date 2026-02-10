# Imaging.FindSingle Method (Bitmap, Bitmap)

> **Summary:** Searches for the specified feature in the image using DefaultImagingFindOptions.


| | ImagingFindSingle Method (Bitmap, Bitmap) |
|---|---|

 
> **Summary:** Searches for the specified feature in the image using [Default](P_Ranorex_Imaging_FindOptions_Default.md)[Imaging FindOptions](T_Ranorex_Imaging_FindOptions.md).
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static ImagingMatch FindSingle(
	Bitmap image,
	Bitmap feature
)Public Shared Function FindSingle ( 
	image As Bitmap,
	feature As Bitmap
) As ImagingMatch
```

 
#### Parameters
 image Type: System.Drawing Bitmap 
 The image to search in. feature Type: System.Drawing Bitmap 
 The image to search for. 
#### Return Value
 Type: Imaging Match 
 The first or best Imaging Match found (as specified in the Default options). Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If image is null . |
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If feature is null . |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the feature is greater in size than the image . |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the bitmap format of the feature cannot be converted to that of the image . |
| [ImageNotFoundException](T_Ranorex_ImageNotFoundException.md) | If the feature could not be found. |

 See Also 
#### Reference
 Imaging Class FindSingle Overload Ranorex Namespace