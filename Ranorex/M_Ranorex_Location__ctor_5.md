# Location Constructor (Bitmap, Location, Imaging.FindOptions)

> **Summary:** Initializes a new instance of the Location class using an image to search for and a relative location inside the found image.


| | Location Constructor (Bitmap, Location, ImagingFindOptions) |
|---|---|

 
> **Summary:** Initializes a new instance of the [Location](T_Ranorex_Location.md) class using an image to search for and a relative location inside the found image.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Location(
	Bitmap feature,
	Location locationInFeature,
	ImagingFindOptions featureOptions
)Public Sub New ( 
	feature As Bitmap,
	locationInFeature As Location,
	featureOptions As ImagingFindOptions
)
```

 
#### Parameters
 feature Type: System.Drawing Bitmap 
 The image that should be found inside the element. The location refers to the inner location inside the image found in the element. locationInFeature Type: Ranorex Location 
 Specifies the location inside the image found in the element that this location refers to. featureOptions Type: Ranorex Imaging FindOptions 
 A Imaging FindOptions instance that defines the options for the search. See Also 
#### Reference
 Location Class Location Overload Ranorex Namespace