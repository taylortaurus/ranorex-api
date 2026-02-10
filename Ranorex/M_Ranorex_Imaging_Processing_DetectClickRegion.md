# Imaging.Processing.DetectClickRegion Method

> **Summary:** Tries to find a region in the image containing useful information by iterative inflation of the start rectangle. The algorithm stops if no more information is gained through inflation.


| | ImagingProcessingDetectClickRegion Method |
|---|---|

 
> **Summary:** Tries to find a region in the image containing useful information by iterative inflation of the start rectangle. The algorithm stops if no more information is gained through inflation.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Bitmap DetectClickRegion(
	Bitmap input,
	Rectangle startRect,
	out Rectangle result
)Public Shared Function DetectClickRegion ( 
	input As Bitmap,
	startRect As Rectangle,
	<OutAttribute> ByRef result As Rectangle
) As Bitmap
```

 
#### Parameters
 input Type: System.Drawing Bitmap 
 The input image. startRect Type: System.Drawing Rectangle 
 The start region. result Type: System.Drawing Rectangle 
 The resulting region. 
#### Return Value
 Type: Bitmap 
 The resulting detected region. Returns a empty region if the information content in the region is too low. See Also 
#### Reference
 Imaging Processing Class Ranorex Namespace