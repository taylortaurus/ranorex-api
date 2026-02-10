# Location Implicit Conversion (String to Location)

> **Summary:** Performs an implicit conversion from String to Location.


| | Location Conversion (String to Location) |
|---|---|

 
> **Summary:** Performs an implicit conversion from [String](https://docs.microsoft.com/dotnet/api/system.string) to [Location](T_Ranorex_Location.md).
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static implicit operator Location (
	string location
)Public Shared Widening Operator CType ( 
	location As String
) As Location
```

 
#### Parameters
 location Type: System String 
 The location (as string). 
#### Return Value
 Type: Location 
 The result of the conversion. Exceptions 
| Exception | Condition |
|---|---|
| [FormatException](https://docs.microsoft.com/dotnet/api/system.formatexception) | If the string representation is not valid. |

 See Also 
#### Reference
 Location Class Overload Ranorex Namespace