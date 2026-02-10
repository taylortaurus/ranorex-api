# Validate.Options.Parse Method

> **Summary:** Parses the given String and returns a new ValidateOptions instance.


| | ValidateOptionsParse Method |
|---|---|

 
> **Summary:** Parses the given [String](https://docs.microsoft.com/dotnet/api/system.string) and returns a new [Validate Options](T_Ranorex_Validate_Options.md) instance.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static ValidateOptions Parse(
	string optionsString
)Public Shared Function Parse ( 
	optionsString As String
) As ValidateOptions
```

 
#### Parameters
 optionsString Type: System String 
 A string representing the find options. 
#### Return Value
 Type: Validate Options 
 A new Validate Options corresponding to the given String . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If optionsString is null . |
| [FormatException](https://docs.microsoft.com/dotnet/api/system.formatexception) | If optionsString has an invalid format. |

 See Also 
#### Reference
 Validate Options Class Ranorex Namespace