# Location Implicit Conversion (Bitmap to Location)

> **Summary:** Performs an implicit conversion from Bitmap to Location.


| | Location Conversion (Bitmap to Location) |
|---|---|

 
> **Summary:** Performs an implicit conversion from [Bitmap](https://docs.microsoft.com/dotnet/api/system.drawing.bitmap) to [Location](T_Ranorex_Location.md).
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static implicit operator Location (
	Bitmap feature
)Public Shared Widening Operator CType ( 
	feature As Bitmap
) As Location
```

 
#### Parameters
 feature Type: System.Drawing Bitmap 
 A bitmap to search for inside an element. 
#### Return Value
 Type: Location 
 A Location instance that refers to the center of the image found in an element. See Also 
#### Reference
 Location Class Overload Ranorex Namespace