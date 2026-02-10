# Report.Link Method (String)

> **Summary:** Adds the specified link to the report. If the link is a relative file path or points to a file within the report directory, the linked file will also be included in zipped or copied versions of the report.


| | ReportLink Method (String) |
|---|---|

 
> **Summary:** Adds the specified link to the report. If the link is a relative file path or points to a file within the report directory, the linked file will also be included in zipped or copied versions of the report.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Link(
	string link
)Public Shared Sub Link ( 
	link As String
)
```

 
#### Parameters
 link Type: System String 
 The link to add to the report. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If link is null . |

 See Also 
#### Reference
 Report Class Link Overload Ranorex Namespace