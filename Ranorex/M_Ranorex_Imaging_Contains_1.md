# Imaging.Contains Method (Element, Bitmap, Imaging.FindOptions)

> **Summary:** Searches for the specified feature in (a screenshot of) the element and returns whether the feature is found.


| | ImagingContains Method (Element, Bitmap, ImagingFindOptions) |
|---|---|

 
> **Summary:** Searches for the specified feature in (a screenshot of) the element and returns whether the feature is found.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool Contains(
	Element element,
	Bitmap feature,
	ImagingFindOptions options
)Public Shared Function Contains ( 
	element As Element,
	feature As Bitmap,
	options As ImagingFindOptions
) As Boolean
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to make a screenshot of in which will be searched. feature Type: System.Drawing Bitmap 
 The image to search for. options Type: Ranorex Imaging FindOptions 
 A Imaging FindOptions instance that defines the options for the search. 
#### Return Value
 Type: Boolean 
 True if the feature is found, otherwise false . Exceptions 
| Exception | Condition |
|---|---|
| [RanorexException](T_Ranorex_RanorexException.md) | If capturing a screenshot of the element fails. |
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If element is null . |
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If feature is null . |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the feature is greater in size than the screenshot of the element . |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the bitmap format of the feature cannot be converted to that (color image, [Format24bppRgb](https://docs.microsoft.com/dotnet/api/system.drawing.imaging.pixelformat)) of the screenshot of the element . |

 See Also 
#### Reference
 Imaging Class Contains Overload Ranorex Namespace