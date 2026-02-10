# Imaging.Find Method (Bitmap, Bitmap)

> **Summary:** Searches for the specified feature in the image and returns a list of ImagingMatches using DefaultImagingFindOptions.


| | ImagingFind Method (Bitmap, Bitmap) |
|---|---|

 
> **Summary:** Searches for the specified feature in the image and returns a list of [Imaging Match](T_Ranorex_Imaging_Match.md)es using [Default](P_Ranorex_Imaging_FindOptions_Default.md)[Imaging FindOptions](T_Ranorex_Imaging_FindOptions.md).
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static List<ImagingMatch> Find(
	Bitmap image,
	Bitmap feature
)Public Shared Function Find ( 
	image As Bitmap,
	feature As Bitmap
) As List(Of ImagingMatch)
```

 
#### Parameters
 image Type: System.Drawing Bitmap 
 The image to search in. feature Type: System.Drawing Bitmap 
 The image to search for. 
#### Return Value
 Type: List Imaging Match 
 A list of Imaging Match es found. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If image is null . |
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If feature is null . |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the feature is greater in size than the image . |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the bitmap format of the feature cannot be converted to that of the image . |

 See Also 
#### Reference
 Imaging Class Find Overload Ranorex Namespace