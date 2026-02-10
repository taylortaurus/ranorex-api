# Location.Feature Property

> **Summary:** Gets or sets an image that should be searched inside an element.


| | LocationFeature Property |
|---|---|

 
> **Summary:** Gets or sets an image that should be searched inside an element.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Bitmap Feature { get; set; }Public Property Feature As Bitmap
	Get
	Set
```

 
#### Property Value
 Type: Bitmap Remarks If this property is set (to a value different from null ), this location refers to the image found inside an element. That mean, the FixedLocation and ProportionalLocation properties are relative to the location of the image found inside an element. See Also 
#### Reference
 Location Class Ranorex Namespace