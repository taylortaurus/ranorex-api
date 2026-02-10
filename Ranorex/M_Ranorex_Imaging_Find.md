# Imaging.Find Method (Element, Bitmap)

> **Summary:** Searches for the specified feature in (a screenshot of) the element and returns a list of ImagingMatches using DefaultImagingFindOptions.


| | ImagingFind Method (Element, Bitmap) |
|---|---|

 
> **Summary:** Searches for the specified feature in (a screenshot of) the element and returns a list of [Imaging Match](T_Ranorex_Imaging_Match.md)es using [Default](P_Ranorex_Imaging_FindOptions_Default.md)[Imaging FindOptions](T_Ranorex_Imaging_FindOptions.md).
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static List<ImagingMatch> Find(
	Element element,
	Bitmap feature
)Public Shared Function Find ( 
	element As Element,
	feature As Bitmap
) As List(Of ImagingMatch)
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to make a screenshot of in which will be searched. feature Type: System.Drawing Bitmap 
 The image to search for. 
#### Return Value
 Type: List Imaging Match 
 A list of Imaging Match es found. Exceptions 
| Exception | Condition |
|---|---|
| [RanorexException](T_Ranorex_RanorexException.md) | If capturing a screenshot of the element fails. |
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If element is null . |
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If feature is null . |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the feature is greater in size than the screenshot of the element . |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the bitmap format of the feature cannot be converted to that (color image, [Format24bppRgb](https://docs.microsoft.com/dotnet/api/system.drawing.imaging.pixelformat)) of the screenshot of the element . |

 See Also 
#### Reference
 Imaging Class Find Overload Ranorex Namespace