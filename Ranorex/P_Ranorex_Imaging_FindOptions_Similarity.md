# Imaging.FindOptions.Similarity Property

> **Summary:** Gets or sets the minimum similarity that the feature needs to have with the image to be considered a match.


| | ImagingFindOptionsSimilarity Property |
|---|---|

 
> **Summary:** Gets or sets the minimum similarity that the feature needs to have with the image to be considered a match.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic double Similarity { get; set; }Public Property Similarity As Double
	Get
	Set
```

 
#### Property Value
 Type: Double Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | If the value lies outside the interval 0.0 and 1.0. |

 Remarks A smaller similarity causes the search to take longer as more pixels need to be processed before a point in the image can be certain to be no match. See Also 
#### Reference
 Imaging FindOptions Class Ranorex Namespace