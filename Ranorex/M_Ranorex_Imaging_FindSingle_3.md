# Imaging.FindSingle Method (Bitmap, Bitmap, Imaging.FindOptions)

> **Summary:** Searches for the specified feature in the image.


| | ImagingFindSingle Method (Bitmap, Bitmap, ImagingFindOptions) |
|---|---|

 
> **Summary:** Searches for the specified feature in the image .
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static ImagingMatch FindSingle(
	Bitmap image,
	Bitmap feature,
	ImagingFindOptions options
)Public Shared Function FindSingle ( 
	image As Bitmap,
	feature As Bitmap,
	options As ImagingFindOptions
) As ImagingMatch
```

 
#### Parameters
 image Type: System.Drawing Bitmap 
 The image to search in. feature Type: System.Drawing Bitmap 
 The image to search for. options Type: Ranorex Imaging FindOptions 
 A Imaging FindOptions instance that defines the options for the search. 
#### Return Value
 Type: Imaging Match 
 The first or best Imaging Match found (as specified in the options ). Exceptions 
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