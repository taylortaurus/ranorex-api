# Location.TryParse Method

> **Summary:** Tries to creates a new instance of the Location class from its string representation.


| | LocationTryParse Method |
|---|---|

 
> **Summary:** Tries to creates a new instance of the [Location](T_Ranorex_Location.md) class from its string representation.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool TryParse(
	string locationString,
	out Location location
)Public Shared Function TryParse ( 
	locationString As String,
	<OutAttribute> ByRef location As Location
) As Boolean
```

 
#### Parameters
 locationString Type: System String 
 The location string. Supports various different formats. location Type: Ranorex Location 
 When this method returns, contains the new Location instance if conversion was successful, otherwise null . 
#### Return Value
 Type: Boolean 
 True if the conversion was successful, otherwise false . Examples Examples for location strings: 
 '1;2' or '1,2' results in a fixed relative location in pixels. 
 '0.4;0.6' or '.3,.7' results in a location proportional to the elements size. 
 Use of the names of location presets (e.g. 'center') is also permitted. See Also 
#### Reference
 Location Class Ranorex Namespace