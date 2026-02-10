# Imaging.Processing.FindImage Method

> **Summary:** Searches for the specified feature in the image and returns a list of ImagingMatches.


| | ImagingProcessingFindImage Method |
|---|---|

 
> **Summary:** Searches for the specified feature in the image and returns a list of [Imaging Match](T_Ranorex_Imaging_Match.md)es.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static List<ImagingMatch> FindImage(
	Bitmap image,
	Bitmap feature,
	double similarityThreshold,
	int windowRadius,
	int maxMatches,
	bool[,] ignoreMap = null
)Public Shared Function FindImage ( 
	image As Bitmap,
	feature As Bitmap,
	similarityThreshold As Double,
	windowRadius As Integer,
	maxMatches As Integer,
	Optional ignoreMap As Boolean(,) = Nothing
) As List(Of ImagingMatch)
```

 
#### Parameters
 image Type: System.Drawing Bitmap 
 The image to search in. feature Type: System.Drawing Bitmap 
 The image to search for. similarityThreshold Type: System Double 
 A value between 0.0 and 1.0 (inclusive) that defines the similarity the feature needs to have with the image to be considered a match. windowRadius Type: System Int32 
 Specifies the radius of a window in which only the match with the greatest similarity is reported. maxMatches Type: System Int32 
 Defines the maximum number of matches to return; or 0 to not define a limit for the number of matches. ignoreMap (Optional) Type: System Boolean 
 A two dimensional map of the reference image pixels. Is the pixel set to true in this map it will be ignored for comparison. 
#### Return Value
 Type: List Imaging Match 
 A list of Imaging Match es found. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If image is null . |
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If feature is null . |
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | If similarityThreshold lies outside the interval 0.0 and 1.0. |
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | If maxMatches is negative. |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the feature is greater in size than the image . |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the bitmap format of the feature cannot be converted to that of the image . |

 See Also 
#### Reference
 Imaging Processing Class Ranorex Namespace