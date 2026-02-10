# Imaging.Processing.Preprocess Method (Bitmap, Boolean, Boolean, Boolean, Boolean, Double, Double, Point)

> **Summary:** Preprocesses the specified image by converting it to a grayscale image, detecting object edges, thresholding, and/or resizing/scaling it.


| | ImagingProcessingPreprocess Method (Bitmap, Boolean, Boolean, Boolean, Boolean, Double, Double, Point) |
|---|---|

 
> **Summary:** Preprocesses the specified image by converting it to a grayscale image, detecting object edges, thresholding, and/or resizing/scaling it.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Bitmap Preprocess(
	Bitmap image,
	bool grayscale,
	ref bool edges,
	bool useSobel,
	bool threshold,
	double scaleWidth,
	double scaleHeight,
	out Point offset
)Public Shared Function Preprocess ( 
	image As Bitmap,
	grayscale As Boolean,
	ByRef edges As Boolean,
	useSobel As Boolean,
	threshold As Boolean,
	scaleWidth As Double,
	scaleHeight As Double,
	<OutAttribute> ByRef offset As Point
) As Bitmap
```

 
#### Parameters
 image Type: System.Drawing Bitmap 
 An image. grayscale Type: System Boolean 
 If true and image is not already a grayscale image, converts the image to a grayscale image (see ConvertRgbToGrayscaleImage(Bitmap) ). edges Type: System Boolean 
 If true , tries to detect object edges in the image (see DetectEdges(Bitmap) ). If the image width or height is smaller than 3 pixels, no edge detection will be performed and this parameter will be false when the method returns. useSobel Type: System Boolean 
 Decides which edge detection algorithm to use if edges is true . If true , the Sobel edge detection algorithm is used (see DetectEdgesSobel(Bitmap) ), otherwise Laplace is used (see DetectEdgesLaplace(Bitmap) ). threshold Type: System Boolean 
 If true , a threshold (128) is applied to the image (see Threshold(Bitmap, Byte) ). scaleWidth Type: System Double 
 If not equal to 1.0, the width of the image will be scaled using the specified factor (see Resize(Bitmap, Double, Double) ). scaleHeight Type: System Double 
 If not equal to 1.0, the height of the image will be scaled using the specified factor (see Resize(Bitmap, Double, Double) ). offset Type: System.Drawing Point 
 When this method returns, contains a point that specifies the number of pixels the image has been cropped. Cropping takes place to remove a margin that comes from applying an edge detection filter on the image. 
#### Return Value
 Type: Bitmap 
 The preprocessed image. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If image is null . |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the input image is not a grayscale image, needs to be converted to such, and cannot be converted to [Format24bppRgb](https://docs.microsoft.com/dotnet/api/system.drawing.imaging.pixelformat) pixel format (i.e. if it is no color image in a 32 bit format). |

 See Also 
#### Reference
 Imaging Processing Class Preprocess Overload Ranorex Namespace