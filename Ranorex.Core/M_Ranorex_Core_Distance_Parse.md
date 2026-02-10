# Distance.Parse Method

> **Summary:** Converts a string representation of a distance to its distance equivalent.


| | DistanceParse Method |
|---|---|

 
> **Summary:** Converts a string representation of a distance to its distance equivalent.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Distance Parse(
	string s
)Public Shared Function Parse ( 
	s As String
) As Distance
```

 
#### Parameters
 s Type: System String 
 A string containing the distance to convert. 
#### Return Value
 Type: Distance 
 A new distance parsed from the given string Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If the given string is null. |
| [ArgumentException](https://docs.microsoft.com/dotnet/api/system.argumentexception) | If the given string is not a numeric type (int or double). |
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | If the given string is a negative number. |

 See Also 
#### Reference
 Distance Structure Ranorex.Core Namespace