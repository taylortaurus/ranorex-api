# ReportLevel.Parse Method

> **Summary:** Parses reportLevelString and returns a new ReportLevel instance.


| | ReportLevelParse Method |
|---|---|

 
> **Summary:** Parses reportLevelString and returns a new [ReportLevel](T_Ranorex_ReportLevel.md) instance.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static ReportLevel Parse(
	string reportLevelString
)Public Shared Function Parse ( 
	reportLevelString As String
) As ReportLevel
```

 
#### Parameters
 reportLevelString Type: System String 
 A string representing a report level. 
#### Return Value
 Type: ReportLevel 
 A new ReportLevel corresponding to reportLevelString . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If reportLevelString is null . |
| [FormatException](https://docs.microsoft.com/dotnet/api/system.formatexception) | If reportLevelString has an invalid format. |

 See Also 
#### Reference
 ReportLevel Structure Ranorex Namespace