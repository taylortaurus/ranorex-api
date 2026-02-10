# Imaging.Resize Method (Bitmap, Int32, Int32)

> **Summary:** Resizes the input image.


| | ImagingResize Method (Bitmap, Int32, Int32) |
|---|---|

 
> **Summary:** Resizes the input image.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Bitmap Resize(
	Bitmap input,
	int width,
	int height
)Public Shared Function Resize ( 
	input As Bitmap,
	width As Integer,
	height As Integer
) As Bitmap
```

 
#### Parameters
 input Type: System.Drawing Bitmap 
 An image. width Type: System Int32 
 The width the image should be resized to. height Type: System Int32 
 The height the image should be resized to. 
#### Return Value
 Type: Bitmap 
 The resized image with the specified width and height . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If input is null. |
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | If width or height are not positive. |

 See Also 
#### Reference
 Imaging Class Resize Overload Ranorex Namespace