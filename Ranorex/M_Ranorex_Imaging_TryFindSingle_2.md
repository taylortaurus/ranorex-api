# Imaging.TryFindSingle Method (Bitmap, Bitmap, Imaging.FindOptions, Imaging.Match)

> **Summary:** Tries to find the specified feature in the image.


| | ImagingTryFindSingle Method (Bitmap, Bitmap, ImagingFindOptions, ImagingMatch) |
|---|---|

 
> **Summary:** Tries to find the specified feature in the image .
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool TryFindSingle(
	Bitmap image,
	Bitmap feature,
	ImagingFindOptions options,
	out ImagingMatch match
)Public Shared Function TryFindSingle ( 
	image As Bitmap,
	feature As Bitmap,
	options As ImagingFindOptions,
	<OutAttribute> ByRef match As ImagingMatch
) As Boolean
```

 
#### Parameters
 image Type: System.Drawing Bitmap 
 The image to search in. feature Type: System.Drawing Bitmap 
 The image to search for. options Type: Ranorex Imaging FindOptions 
 A Imaging FindOptions instance that defines the options for the search. match Type: Ranorex Imaging Match 
 The first or best Imaging Match found (as specified in the options ), null if the search failed for any reason or no match was found. 
#### Return Value
 Type: Boolean 
 True if a match was found, false otherwise. See Also 
#### Reference
 Imaging Class TryFindSingle Overload Ranorex Namespace