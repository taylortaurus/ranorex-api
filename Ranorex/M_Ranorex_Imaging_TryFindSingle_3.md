# Imaging.TryFindSingle Method (Bitmap, Bitmap, Imaging.Match)

> **Summary:** Tries to find the specified feature in the image using DefaultImagingFindOptions.


| | ImagingTryFindSingle Method (Bitmap, Bitmap, ImagingMatch) |
|---|---|

 
> **Summary:** Tries to find the specified feature in the image using [Default](P_Ranorex_Imaging_FindOptions_Default.md)[Imaging FindOptions](T_Ranorex_Imaging_FindOptions.md).
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool TryFindSingle(
	Bitmap image,
	Bitmap feature,
	out ImagingMatch match
)Public Shared Function TryFindSingle ( 
	image As Bitmap,
	feature As Bitmap,
	<OutAttribute> ByRef match As ImagingMatch
) As Boolean
```

 
#### Parameters
 image Type: System.Drawing Bitmap 
 The image to search in. feature Type: System.Drawing Bitmap 
 The image to search for. match Type: Ranorex Imaging Match 
 The first or best Imaging Match found (as specified in the Default options), null if the search failed for any reason or no match was found. 
#### Return Value
 Type: Boolean 
 True if a match was found, false otherwise. See Also 
#### Reference
 Imaging Class TryFindSingle Overload Ranorex Namespace