# Imaging.FindSingle Method (Element, Bitmap, Imaging.FindOptions)

> **Summary:** Searches for the specified feature in (a screenshot of) the element.


| | ImagingFindSingle Method (Element, Bitmap, ImagingFindOptions) |
|---|---|

 
> **Summary:** Searches for the specified feature in (a screenshot of) the element .
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static ImagingMatch FindSingle(
	Element element,
	Bitmap feature,
	ImagingFindOptions options
)Public Shared Function FindSingle ( 
	element As Element,
	feature As Bitmap,
	options As ImagingFindOptions
) As ImagingMatch
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to make a screenshot of in which will be searched. feature Type: System.Drawing Bitmap 
 The image to search for. options Type: Ranorex Imaging FindOptions 
 A Imaging FindOptions instance that defines the options for the search. 
#### Return Value
 Type: Imaging Match 
 The first or best Imaging Match found (as specified in the options ). Exceptions 
| Exception | Condition |
|---|---|
| [RanorexException](T_Ranorex_RanorexException.md) | If capturing a screenshot of the element fails. |
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If element is null . |
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If feature is null . |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the feature is greater in size than the screenshot of the element . |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the bitmap format of the feature cannot be converted to that (color image, [Format24bppRgb](https://docs.microsoft.com/dotnet/api/system.drawing.imaging.pixelformat)) of the screenshot of the element . |
| [ImageNotFoundException](T_Ranorex_ImageNotFoundException.md) | If the feature could not be found. |

 See Also 
#### Reference
 Imaging Class FindSingle Overload Ranorex Namespace