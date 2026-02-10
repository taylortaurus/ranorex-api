# IReportLogger.LogText Method

> **Summary:** Logs a text message.


| | IReportLoggerLogText Method |
|---|---|

 
> **Summary:** Logs a text message.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyvoid LogText(
	ReportLevel level,
	string category,
	string message,
	bool escape,
	IDictionary<string, string> metaInfos
)Sub LogText ( 
	level As ReportLevel,
	category As String,
	message As String,
	escape As Boolean,
	metaInfos As IDictionary(Of String, String)
)
```

 
#### Parameters
 level Type: Ranorex ReportLevel 
 The message level. category Type: System String 
 The category name. message Type: System String 
 The message text. escape Type: System Boolean 
 Text escaping flag. metaInfos Type: System.Collections.Generic IDictionary String , String 
 Advanced reference information for use in the report. Remarks The Report class calls this method for each attached IReportLogger instance when the Log(ReportLevel, String) method is called. The logger should store the method arguments in the data store. See Also 
#### Reference
 IReportLogger Interface Ranorex.Core Namespace