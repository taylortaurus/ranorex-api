# RepoItemInfo.GetImage Method (String, Rectangle)

> **Summary:** Crops the given image by the specified ID and rectangle.


| | RepoItemInfoGetImage Method (String, Rectangle) |
|---|---|

 
> **Summary:** Crops the given image by the specified ID and rectangle.
 Namespace: Ranorex.Core.Repository 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyprotected CompressedImage GetImage(
	string id,
	Rectangle cropRect
)Protected Function GetImage ( 
	id As String,
	cropRect As Rectangle
) As CompressedImage
```

 
#### Parameters
 id Type: System String 
 The ID of an image to get. cropRect Type: System.Drawing Rectangle 
 The bounds of the sub-image inside the image to return. 
#### Return Value
 Type: CompressedImage 
 The cropped image. See Also 
#### Reference
 RepoItemInfo Class GetImage Overload Ranorex.Core.Repository Namespace