# Location.Parse Method

> **Summary:** Creates a new instance of the Location class from its string representation.


| | LocationParse Method |
|---|---|

 
> **Summary:** Creates a new instance of the [Location](T_Ranorex_Location.md) class from its string representation.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Location Parse(
	string locationString
)Public Shared Function Parse ( 
	locationString As String
) As Location
```

 
#### Parameters
 locationString Type: System String 
 The location string. Supports various different formats. 
#### Return Value
 Type: Location 
 The new instance. Exceptions 
| Exception | Condition |
|---|---|
| [FormatException](https://docs.microsoft.com/dotnet/api/system.formatexception) | If the string representation is not valid. |

 Examples Examples for location strings: 
 '1;2' or '1,2' results in a fixed relative location in pixels. 
 '0.4;0.6' or '.3,.7' results in a location proportional to the elements size. 
 Use of the names of location presets (e.g. 'center') is also permitted. See Also 
#### Reference
 Location Class Ranorex Namespace