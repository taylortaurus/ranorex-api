# Report.Snapshot Method (ReportLevel, String, String, Element, IReportMetadata[])

> **Summary:** Creates and stores a snapshot of the specified target element and adds a link to the snapshot to the report.


| | ReportSnapshot Method (ReportLevel, String, String, Element, IReportMetadata) |
|---|---|

 
> **Summary:** Creates and stores a snapshot of the specified target element and adds a link to the snapshot to the report.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Snapshot(
	ReportLevel level,
	string category,
	string message,
	Element target,
	params IReportMetadata[] metaData
)Public Shared Sub Snapshot ( 
	level As ReportLevel,
	category As String,
	message As String,
	target As Element,
	ParamArray metaData As IReportMetadata()
)
```

 
#### Parameters
 level Type: Ranorex ReportLevel 
 The reporting level of the message. category Type: System String 
 The category name. message Type: System String 
 An optional message to log to the report. target Type: Ranorex.Core Element 
 The target element to create the snapshot of. metaData Type: Ranorex.Core IReportMetadata 
 Advanced reference information for use in the report. Used by Ranorex internally. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If target is null . |

 See Also 
#### Reference
 Report Class Snapshot Overload Ranorex Namespace