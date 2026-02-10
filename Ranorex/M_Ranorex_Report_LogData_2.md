# Report.LogData Method (ReportLevel, String, String, Object, IReportMetadata[])

> **Summary:** Logs a data message.


| | ReportLogData Method (ReportLevel, String, String, Object, IReportMetadata) |
|---|---|

 
> **Summary:** Logs a data message.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void LogData(
	ReportLevel level,
	string category,
	string message,
	Object data,
	params IReportMetadata[] metaData
)Public Shared Sub LogData ( 
	level As ReportLevel,
	category As String,
	message As String,
	data As Object,
	ParamArray metaData As IReportMetadata()
)
```

 
#### Parameters
 level Type: Ranorex ReportLevel 
 The reporting level of the message. category Type: System String 
 The category name. message Type: System String 
 An optional message for the data. data Type: System Object 
 The data object to log. metaData Type: Ranorex.Core IReportMetadata 
 Advanced reference information for use in the report. Used by Ranorex internally. Remarks Note that this is not support by all loggers, nor are all data types supported. See Also 
#### Reference
 Report Class LogData Overload Ranorex Namespace