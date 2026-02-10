# ConsoleLogger.LogText Method

> **Summary:** Logs a text message.


| | ConsoleLoggerLogText Method |
|---|---|

 
> **Summary:** Logs a text message.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void LogText(
	ReportLevel level,
	string category,
	string message,
	bool escape,
	IDictionary<string, string> metaInfos
)Public Sub LogText ( 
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
 Advanced reference information for use in the report. 
#### Implements
 IReportLogger LogText(ReportLevel, String, String, Boolean, IDictionary String, String ) 
 See Also 
#### Reference
 ConsoleLogger Class Ranorex.Core Namespace