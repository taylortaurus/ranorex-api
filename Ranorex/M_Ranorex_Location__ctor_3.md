# Location Constructor (Bitmap, Imaging.FindOptions)

> **Summary:** Initializes a new instance of the Location class specifying an image to search for using the specified options.


| | Location Constructor (Bitmap, ImagingFindOptions) |
|---|---|

 
> **Summary:** Initializes a new instance of the [Location](T_Ranorex_Location.md) class specifying an image to search for using the specified options.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Location(
	Bitmap feature,
	ImagingFindOptions featureOptions
)Public Sub New ( 
	feature As Bitmap,
	featureOptions As ImagingFindOptions
)
```

 
#### Parameters
 feature Type: System.Drawing Bitmap 
 The image that should be found inside the element. The location refers to the center of the image found in the element. featureOptions Type: Ranorex Imaging FindOptions 
 A Imaging FindOptions instance that defines the options for the search. See Also 
#### Reference
 Location Class Location Overload Ranorex Namespace