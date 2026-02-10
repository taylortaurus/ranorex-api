# PerfTracing.TraceKeyboardInput Method

> **Summary:** Traces performance information related to a keyboard input action.


| | PerfTracingTraceKeyboardInput Method |
|---|---|

 
> **Summary:** Traces performance information related to a keyboard input action.
 Namespace: Ranorex.Core.Tracing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void TraceKeyboardInput(
	IPerfInterval interval,
	IReportMetadata reportMetadata,
	string type,
	Duration pressTime
)Public Shared Sub TraceKeyboardInput ( 
	interval As IPerfInterval,
	reportMetadata As IReportMetadata,
	type As String,
	pressTime As Duration
)
```

 
#### Parameters
 interval Type: Ranorex.Core.Tracing IPerfInterval 
 The performance interval to trace. reportMetadata Type: Ranorex.Core IReportMetadata 
 Report metadata related to to this input action (e.g. a RepoItemInfo or RepoGenBaseFolder . type Type: System String 
 The type of input action taken (e.g. press, up, down, sequence, ..) pressTime Type: Ranorex Duration 
 The key press time configured for this action. See Also 
#### Reference
 PerfTracing Class Ranorex.Core.Tracing Namespace