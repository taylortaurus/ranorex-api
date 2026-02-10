# Report.LogHtml Method (ReportLevel, String, String, IReportMetadata[])

> **Summary:** Logs a message. The message must contain valid XHTML markup.


| | ReportLogHtml Method (ReportLevel, String, String, IReportMetadata) |
|---|---|

 
> **Summary:** Logs a message. The message must contain valid XHTML markup.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void LogHtml(
	ReportLevel level,
	string category,
	string messageHtml,
	params IReportMetadata[] metaData
)Public Shared Sub LogHtml ( 
	level As ReportLevel,
	category As String,
	messageHtml As String,
	ParamArray metaData As IReportMetadata()
)
```

 
#### Parameters
 level Type: Ranorex ReportLevel 
 The reporting level of the message. category Type: System String 
 The category name. messageHtml Type: System String 
 The message text itself. metaData Type: Ranorex.Core IReportMetadata 
 Advanced reference information for use in the report. Used by Ranorex internally. See Also 
#### Reference
 Report Class LogHtml Overload Ranorex Namespace