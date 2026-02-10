# Report.Link Method (ReportLevel, String, String, String, IReportMetadata[])

> **Summary:** Adds the specified link to the report. If the link is a relative file path or points to a file within the report directory, the linked file will also be included in zipped or copied versions of the report.


| | ReportLink Method (ReportLevel, String, String, String, IReportMetadata) |
|---|---|

 
> **Summary:** Adds the specified link to the report. If the link is a relative file path or points to a file within the report directory, the linked file will also be included in zipped or copied versions of the report.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Link(
	ReportLevel level,
	string category,
	string message,
	string link,
	params IReportMetadata[] metaData
)Public Shared Sub Link ( 
	level As ReportLevel,
	category As String,
	message As String,
	link As String,
	ParamArray metaData As IReportMetadata()
)
```

 
#### Parameters
 level Type: Ranorex ReportLevel 
 The reporting level of the message. category Type: System String 
 The category name. message Type: System String 
 An optional message to log to the report. link Type: System String 
 The link to add to the report. metaData Type: Ranorex.Core IReportMetadata 
 Advanced reference information for use in the report. Used by Ranorex internally. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If category or link are null . |

 See Also 
#### Reference
 Report Class Link Overload Ranorex Namespace