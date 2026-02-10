# Distance.TryParse Method

> **Summary:** Converts a string representation of a distance to its distance equivalent. The return value indicates whether the conversion succeeded.


| | DistanceTryParse Method |
|---|---|

 
> **Summary:** Converts a string representation of a distance to its distance equivalent. The return value indicates whether the conversion succeeded.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool TryParse(
	string s,
	out Distance d
)Public Shared Function TryParse ( 
	s As String,
	<OutAttribute> ByRef d As Distance
) As Boolean
```

 
#### Parameters
 s Type: System String 
 A string containing the distance to convert. d Type: Ranorex.Core Distance 
 The parsed distance 
#### Return Value
 Type: Boolean 
 When this method returns, 'd' contains the distance equivalent if the conversion succeeded, or Distance(0) if the conversion failed. The conversion fails if parameter 's' is null, Empty , it has a invalid format or the given string represents a negative number. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If the given string is null. |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the given string is not a numeric type (int or double). |
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | If the given string is a negative number. |

 See Also 
#### Reference
 Distance Structure Ranorex.Core Namespace