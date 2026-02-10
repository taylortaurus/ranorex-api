# Imaging.FindOptions.Clipping Property

> **Summary:** Gets or sets a clipping rectangle in the image that defines the region where the search takes place, i.e. not the whole image is searched but only this rectangle inside it.


| | ImagingFindOptionsClipping Property |
|---|---|

 
> **Summary:** Gets or sets a clipping rectangle in the image that defines the region where the search takes place, i.e. not the whole image is searched but only this rectangle inside it.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Rectangle Clipping { get; set; }Public Property Clipping As Rectangle
	Get
	Set
```

 
#### Property Value
 Type: Rectangle Remarks The clipping rectangle will always be applied to the first argument of a method, i.e. for the FindSingle(Bitmap, Bitmap) method the value of this property is only applied to the image argument. See Also 
#### Reference
 Imaging FindOptions Class Ranorex Namespace