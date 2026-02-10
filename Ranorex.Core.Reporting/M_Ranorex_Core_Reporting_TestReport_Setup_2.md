# TestReport.Setup Method (ReportLevel, String, Boolean, Boolean, Duration, String)

> **Summary:** Sets up the reporting environment.


| | TestReportSetup Method (ReportLevel, String, Boolean, Boolean, Duration, String) |
|---|---|

 
> **Summary:** Sets up the reporting environment.
 Namespace: Ranorex.Core.Reporting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Setup(
	ReportLevel minLevel,
	string fileName,
	bool logToConsole,
	bool enableTracingScreenshots,
	Duration writeInterval,
	string customReportFileLocation
)Public Shared Sub Setup ( 
	minLevel As ReportLevel,
	fileName As String,
	logToConsole As Boolean,
	enableTracingScreenshots As Boolean,
	writeInterval As Duration,
	customReportFileLocation As String
)
```

 
#### Parameters
 minLevel Type: Ranorex ReportLevel 
 The minimum ReportLevel for messages that are to be written to the report. fileName Type: System String 
 Name of the XML log file, or null if XML logging should be disabled. logToConsole Type: System Boolean 
 If set to true , logging to console is enabled. enableTracingScreenshots Type: System Boolean 
 Determines whether screenshots should be made for every step. This provides a number of diagnostic screenshots in case of an error. writeInterval Type: Ranorex Duration 
 The time interval for the current report to be saved to the target file. customReportFileLocation Type: System String 
 Folder containing custom report files. See Also 
#### Reference
 TestReport Class Setup Overload Ranorex.Core.Reporting Namespace