# ConsoleLogger.LogData Method

> **Summary:** Logs a data message.


| | ConsoleLoggerLogData Method |
|---|---|

 
> **Summary:** Logs a data message.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void LogData(
	ReportLevel level,
	string category,
	string message,
	Object data,
	IDictionary<string, string> metaInfos
)Public Sub LogData ( 
	level As ReportLevel,
	category As String,
	message As String,
	data As Object,
	metaInfos As IDictionary(Of String, String)
)
```

 
#### Parameters
 level Type: Ranorex ReportLevel 
 The message level. category Type: System String 
 The category name. message Type: System String 
 An optional message for the data. data Type: System Object 
 The message data object. metaInfos Type: System.Collections.Generic IDictionary String , String 
 Advanced reference information for use in the report. 
#### Implements
 IReportLogger LogData(ReportLevel, String, String, Object, IDictionary String, String ) 
 See Also 
#### Reference
 ConsoleLogger Class Ranorex.Core Namespace