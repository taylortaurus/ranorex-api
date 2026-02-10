# Imaging.FindOptions Constructor (Double, Imaging.Preprocessings, Rectangle, Boolean, Double, Duration, IList(Rectangle))

> **Summary:** Creates a new instance.


| | ImagingFindOptions Constructor (Double, ImagingPreprocessings, Rectangle, Boolean, Double, Duration, IListRectangle) |
|---|---|

 
> **Summary:** Creates a new instance.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic FindOptions(
	double similarity,
	ImagingPreprocessings preprocessing,
	Rectangle clipping,
	bool bestMatch,
	double downsizeTargetCosts,
	Duration timeout,
	IList<Rectangle> ignoreRectangles
)Public Sub New ( 
	similarity As Double,
	preprocessing As ImagingPreprocessings,
	clipping As Rectangle,
	bestMatch As Boolean,
	downsizeTargetCosts As Double,
	timeout As Duration,
	ignoreRectangles As IList(Of Rectangle)
)
```

 
#### Parameters
 similarity Type: System Double 
 Sets the Similarity property. preprocessing Type: Ranorex Imaging Preprocessings 
 Sets the Preprocessing property. clipping Type: System.Drawing Rectangle 
 Sets the Clipping property. bestMatch Type: System Boolean 
 Sets the BestMatch property. downsizeTargetCosts Type: System Double 
 Sets the DownsizeTargetCosts property. timeout Type: Ranorex Duration 
 Sets the Timeout property. ignoreRectangles Type: System.Collections.Generic IList Rectangle 
 Sets the IgnoreRectangles property. See Also 
#### Reference
 Imaging FindOptions Class Imaging FindOptions Overload Ranorex Namespace