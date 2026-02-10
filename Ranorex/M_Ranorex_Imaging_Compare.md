# Imaging.Compare Method (Element, Bitmap, Imaging.FindOptions)

> **Summary:** Compares the specified feature with (a screenshot of) the element and returns whether their similarity is greater than or equal to the value specified by options.Similarity.


| | ImagingCompare Method (Element, Bitmap, ImagingFindOptions) |
|---|---|

 
> **Summary:** Compares the specified feature with (a screenshot of) the element and returns whether their similarity is greater than or equal to the value specified by options .[Similarity](P_Ranorex_Imaging_FindOptions_Similarity.md).
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool Compare(
	Element element,
	Bitmap feature,
	ImagingFindOptions options
)Public Shared Function Compare ( 
	element As Element,
	feature As Bitmap,
	options As ImagingFindOptions
) As Boolean
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to make a screenshot of. feature Type: System.Drawing Bitmap 
 The image to compare the screenshot with. options Type: Ranorex Imaging FindOptions 
 The options for the image comparison. The Preprocessing options are applied to both images, the Clipping rectangle only to the screenshot of the element . The Similarity defines the minimum similarity the images need to have. 
#### Return Value
 Type: Boolean 
 True if the similarity of the two (preprocessed) images is greater than or equal to options . Similarity . Exceptions 
| Exception | Condition |
|---|---|
| [RanorexException](T_Ranorex_RanorexException.md) | If capturing a screenshot of the element fails. |
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If element is null . |
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If feature is null . |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the bitmap format of the feature cannot be converted to that of the screenshot of the element . |

 Remarks False will be returned if the feature and the screenshot of the element (after clipping using the rectangle value of options . Clipping ) do not have the same size. See Also 
#### Reference
 Imaging Class Compare Overload Ranorex Namespace