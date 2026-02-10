# PerfTracing.TraceMouseInput Method

> **Summary:** Traces performance information related to a mouse input action.


| | PerfTracingTraceMouseInput Method |
|---|---|

 
> **Summary:** Traces performance information related to a mouse input action.
 Namespace: Ranorex.Core.Tracing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void TraceMouseInput(
	IPerfInterval interval,
	IReportMetadata reportMetadata,
	string type,
	MouseButtons buttons,
	int repeats,
	Duration moveTime
)Public Shared Sub TraceMouseInput ( 
	interval As IPerfInterval,
	reportMetadata As IReportMetadata,
	type As String,
	buttons As MouseButtons,
	repeats As Integer,
	moveTime As Duration
)
```

 
#### Parameters
 interval Type: Ranorex.Core.Tracing IPerfInterval 
 The performance interval to trace. reportMetadata Type: Ranorex.Core IReportMetadata 
 Report metadata related to to this input action (e.g. a RepoItemInfo or RepoGenBaseFolder . type Type: System String 
 The type of input action taken (e.g. click, down, move, ..) buttons Type: System.Windows.Forms MouseButtons 
 The mouse buttons involved in the input action. repeats Type: System Int32 
 The number of repeats for this action (e.g. two for a double-click) moveTime Type: Ranorex Duration 
 The mouse move time configured for this action. See Also 
#### Reference
 PerfTracing Class Ranorex.Core.Tracing Namespace