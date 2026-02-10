# Imaging.Preprocessings Enumeration

> **Summary:** Defines preprocessing steps that can be performed on an image.


| | ImagingPreprocessings Enumeration |
|---|---|

 
> **Summary:** Defines preprocessing steps that can be performed on an image.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[FlagsAttribute]
public enum Preprocessings<FlagsAttribute>
Public Enumeration Preprocessings
```

 Members 
| | Member name | Value | Description |
|---|---|---|---|
| | None | 0 | No preprocessing. |
| | Grayscale | 1 | Convert the image to a grayscale image. |
| | Edges | 3 | Detect object edges in the image using the Laplace edge detection algorithm (includes Grayscale ). |
| | EdgesSobel | 19 | Detect object edges in the image using the Sobel edge detection algorithm (includes Edges ). |
| | Downsize | 4 | Downsize the image. |
| | Threshold | 9 | Convert the image to a black/white image using a threshold (includes Grayscale ). |

 See Also 
#### Reference
 Ranorex Namespace