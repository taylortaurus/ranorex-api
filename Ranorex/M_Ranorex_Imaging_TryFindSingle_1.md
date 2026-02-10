# Imaging.TryFindSingle Method (Element, Bitmap, Imaging.Match)

> **Summary:** Tries to find the specified feature in (a screenshot of) the element using DefaultImagingFindOptions.


| | ImagingTryFindSingle Method (Element, Bitmap, ImagingMatch) |
|---|---|

 
> **Summary:** Tries to find the specified feature in (a screenshot of) the element using [Default](P_Ranorex_Imaging_FindOptions_Default.md)[Imaging FindOptions](T_Ranorex_Imaging_FindOptions.md).
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool TryFindSingle(
	Element element,
	Bitmap feature,
	out ImagingMatch match
)Public Shared Function TryFindSingle ( 
	element As Element,
	feature As Bitmap,
	<OutAttribute> ByRef match As ImagingMatch
) As Boolean
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to make a screenshot of in which will be searched. feature Type: System.Drawing Bitmap 
 The image to search for. match Type: Ranorex Imaging Match 
 The first or best Imaging Match found (as specified in the Default options), null if the search failed for any reason or no match was found. 
#### Return Value
 Type: Boolean 
 True if a match was found, false otherwise. See Also 
#### Reference
 Imaging Class TryFindSingle Overload Ranorex Namespace