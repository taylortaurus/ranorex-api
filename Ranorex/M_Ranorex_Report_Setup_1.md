# Report.Setup Method (ReportLevel, String, Boolean, Boolean)

> **Summary:** Sets up the reporting environment compatible with Ranorex version 2.X.


| | ReportSetup Method (ReportLevel, String, Boolean, Boolean) |
|---|---|

 
> **Summary:** Sets up the reporting environment compatible with Ranorex version 2.X.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Setup(
	ReportLevel minLevel,
	string xmlReportFileName,
	bool logToConsole,
	bool appendExisting
)Public Shared Sub Setup ( 
	minLevel As ReportLevel,
	xmlReportFileName As String,
	logToConsole As Boolean,
	appendExisting As Boolean
)
```

 
#### Parameters
 minLevel Type: Ranorex ReportLevel 
 The minimum ReportLevel for messages that are to be written to the report. xmlReportFileName Type: System String 
 Name of the XML report file, or null if XML logging should be disabled. logToConsole Type: System Boolean 
 if set to true , logging to console is enabled. appendExisting Type: System Boolean 
 if set to true , append to existing XML file instead of overwriting it. See Also 
#### Reference
 Report Class Setup Overload Ranorex Namespace