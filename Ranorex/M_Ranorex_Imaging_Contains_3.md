# Imaging.Contains Method (Bitmap, Bitmap, Imaging.FindOptions)

> **Summary:** Searches for the specified feature in the image and returns whether the feature is found.


| | ImagingContains Method (Bitmap, Bitmap, ImagingFindOptions) |
|---|---|

 
> **Summary:** Searches for the specified feature in the image and returns whether the feature is found.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool Contains(
	Bitmap image,
	Bitmap feature,
	ImagingFindOptions options
)Public Shared Function Contains ( 
	image As Bitmap,
	feature As Bitmap,
	options As ImagingFindOptions
) As Boolean
```

 
#### Parameters
 image Type: System.Drawing Bitmap 
 The image to search in. feature Type: System.Drawing Bitmap 
 The image to search for. options Type: Ranorex Imaging FindOptions 
 A Imaging FindOptions instance that defines the options for the search. 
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