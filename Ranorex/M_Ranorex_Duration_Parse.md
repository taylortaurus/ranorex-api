# Duration.Parse Method

> **Summary:** Parses the given String and returns a new Duration instance.


| | DurationParse Method |
|---|---|

 
> **Summary:** Parses the given [String](https://docs.microsoft.com/dotnet/api/system.string) and returns a new [Duration](T_Ranorex_Duration.md) instance.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Duration Parse(
	string durationString
)Public Shared Function Parse ( 
	durationString As String
) As Duration
```

 
#### Parameters
 durationString Type: System String 
 A string representing a duration. 
#### Return Value
 Type: Duration 
 A new Duration corresponding to the given String . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If durationString is null . |
| [FormatException](https://docs.microsoft.com/dotnet/api/system.formatexception) | If durationString has an invalid format. |

 See Also 
#### Reference
 Duration Class Ranorex Namespace