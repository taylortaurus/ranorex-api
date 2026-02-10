# TechnologyLimitation Constructor (String, String, String, String, TechnologyLimitation.LogToReportOption)

> **Summary:** Creates a new instance.


| | TechnologyLimitation Constructor (String, String, String, String, TechnologyLimitationLogToReportOption) |
|---|---|

 
**Note: This API is now obsolete.**
 
> **Summary:** Creates a new instance.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[ObsoleteAttribute("Use TechnologyLimitation.Builder.")]
public TechnologyLimitation(
	string id,
	string technology,
	string message,
	string helpUrl,
	TechnologyLimitationLogToReportOption logToReport
)<ObsoleteAttribute("Use TechnologyLimitation.Builder.")>
Public Sub New ( 
	id As String,
	technology As String,
	message As String,
	helpUrl As String,
	logToReport As TechnologyLimitationLogToReportOption
)
```

 
#### Parameters
 id Type: System String 
 A unique identifier for the limitation. technology Type: System String 
 The technology that encountered the limitation. message Type: System String 
 A message that describes the limitation. helpUrl Type: System String 
 The relative URL to the corresponding help topic in the Ranorex User Guide. logToReport Type: Ranorex.Core TechnologyLimitation LogToReportOption 
 A value indicating whether this technology limitation should be logged to the Report . See Also 
#### Reference
 TechnologyLimitation Class TechnologyLimitation Overload Ranorex.Core Namespace