# Processing Methods

> **Summary:** Converts a color to a grayscale image (bitmap format Format8bppIndexed).


| | Processing Methods |
|---|---|

 
The [Imaging Processing](T_Ranorex_Imaging_Processing.md) type exposes the following members.
 Methods 
| | Name | Description |
|---|---|---|
| | [ConvertRgbToGrayscaleImage(Bitmap)](M_Ranorex_Imaging_Processing_ConvertRgbToGrayscaleImage.md) | Converts a color to a grayscale image (bitmap format [Format8bppIndexed](https://docs.microsoft.com/dotnet/api/system.drawing.imaging.pixelformat)). |
| | [ConvertRgbToGrayscaleImage(Bitmap, Double, Double, Double)](M_Ranorex_Imaging_Processing_ConvertRgbToGrayscaleImage_1.md) | Converts a color to a grayscale image (bitmap format [Format8bppIndexed](https://docs.microsoft.com/dotnet/api/system.drawing.imaging.pixelformat)) by calculating grayscale values according to the specified color component coefficients. |
| | [ConvertRgbToGrayscaleImageBT709](M_Ranorex_Imaging_Processing_ConvertRgbToGrayscaleImageBT709.md) | Converts a color to a grayscale image (bitmap format [Format8bppIndexed](https://docs.microsoft.com/dotnet/api/system.drawing.imaging.pixelformat)) using color component coefficients specified by the ITU-R Recommendation BT.709: { 0.2126, 0.7152, 0.0722 }. |
| | [ConvertRgbToGrayscaleImageRMY](M_Ranorex_Imaging_Processing_ConvertRgbToGrayscaleImageRMY.md) | Converts a color to a grayscale image (bitmap format [Format8bppIndexed](https://docs.microsoft.com/dotnet/api/system.drawing.imaging.pixelformat)) using color component coefficients { 0.5, 0.419, 0.081 }. |
| | [ConvertRgbToGrayscaleImageY](M_Ranorex_Imaging_Processing_ConvertRgbToGrayscaleImageY.md) | Converts a color to a grayscale image (bitmap format [Format8bppIndexed](https://docs.microsoft.com/dotnet/api/system.drawing.imaging.pixelformat)) using color component coefficients specified by the ITU-R Recommendation BT.601: { 0.299, 0.587, 0.114 }. |
| | [DetectClickRegion](M_Ranorex_Imaging_Processing_DetectClickRegion.md) | Tries to find a region in the image containing useful information by iterative inflation of the start rectangle. The algorithm stops if no more information is gained through inflation. |
| | [DetectEdges](M_Ranorex_Imaging_Processing_DetectEdges.md) | Converts the input images to a grayscale image that contains object edges from the input image. |
| | [DetectEdgesLaplace(Bitmap)](M_Ranorex_Imaging_Processing_DetectEdgesLaplace.md) | Converts the input images to a grayscale image that contains object edges from the input image using a Laplace filter kernel. |
| | [DetectEdgesLaplace(Bitmap, Boolean, Int32 )](M_Ranorex_Imaging_Processing_DetectEdgesLaplace_1.md) | Converts the input images to a grayscale image that contains object edges from the input image using a Laplace filter kernel, optionally scaling grayscale values in the output image. |
| | [DetectEdgesSobel](M_Ranorex_Imaging_Processing_DetectEdgesSobel.md) | Converts the input images to a grayscale image that contains object edges from the input image using the Sobel filtering algorithm. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Filter](M_Ranorex_Imaging_Processing_Filter.md) | Creates a new grayscale image by applying the specified filter kernel on the input image. |
| | [FilterScaled](M_Ranorex_Imaging_Processing_FilterScaled.md) | Creates a new grayscale image by applying the specified filter kernel on the input image. The grayscale values in the output image are scaled to avoid cropping, i.e. so that no output value is smaller than zero or greather than 255. |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [FindImage](M_Ranorex_Imaging_Processing_FindImage.md) | Searches for the specified feature in the image and returns a list of [Imaging Match](T_Ranorex_Imaging_Match.md)es. |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Preprocess(Bitmap, Boolean, Boolean, Boolean, Double, Double)](M_Ranorex_Imaging_Processing_Preprocess.md) | Preprocesses the specified image by converting it to a grayscale image, detecting object edges, thresholding, and/or resizing/scaling it. |
| | [Preprocess(Bitmap, Boolean, Boolean , Boolean, Double, Double, Point )](M_Ranorex_Imaging_Processing_Preprocess_2.md) | Preprocesses the specified image by converting it to a grayscale image, detecting object edges, thresholding, and/or resizing/scaling it. |
| | [Preprocess(Bitmap, Boolean, Boolean , Boolean, Boolean, Double, Double, Point )](M_Ranorex_Imaging_Processing_Preprocess_1.md) | Preprocesses the specified image by converting it to a grayscale image, detecting object edges, thresholding, and/or resizing/scaling it. |
| | [Threshold](M_Ranorex_Imaging_Processing_Threshold.md) | Converts the input image to a black/white image (i.e. an image that contains only two different colors) using the specified threshold value. |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Imaging Processing Class Ranorex Namespace