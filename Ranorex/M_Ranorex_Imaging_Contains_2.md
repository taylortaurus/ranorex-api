# Imaging.Contains Method (Bitmap, Bitmap)

> **Summary:** Searches for the specified feature in the image using DefaultImagingFindOptions and returns whether the feature is found.


| | ImagingContains Method (Bitmap, Bitmap) |
|---|---|

 
> **Summary:** Searches for the specified feature in the image using [Default](P_Ranorex_Imaging_FindOptions_Default.md)[Imaging FindOptions](T_Ranorex_Imaging_FindOptions.md) and returns whether the feature is found.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool Contains(
	Bitmap image,
	Bitmap feature
)Public Shared Function Contains ( 
	image As Bitmap,
	feature As Bitmap
) As Boolean
```

 
#### Parameters
 image Type: System.Drawing Bitmap 
 The image to search in. feature Type: System.Drawing Bitmap 
 The image to search for. 
#### Return Value
 Type: Boolean 
 True if the feature is found, otherwise false . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If image is null . |
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If feature is null . |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the feature is greater in size than the image . |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the bitmap format of the feature cannot be converted to that of the image . |

 See Also 
#### Reference
 Imaging Class Contains Overload Ranorex Namespace