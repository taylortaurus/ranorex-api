# PerfTracing.TraceMisc Method

> **Summary:** Traces performance information related to a generic action or event.


| | PerfTracingTraceMisc Method |
|---|---|

 
> **Summary:** Traces performance information related to a generic action or event.
 Namespace: Ranorex.Core.Tracing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void TraceMisc(
	IPerfInterval interval,
	string type,
	string extra
)Public Shared Sub TraceMisc ( 
	interval As IPerfInterval,
	type As String,
	extra As String
)
```

 
#### Parameters
 interval Type: Ranorex.Core.Tracing IPerfInterval 
 The performance interval to trace. type Type: System String 
 The type of action or event traced. extra Type: System String 
 Extra information pertaining to this event or action. See Also 
#### Reference
 PerfTracing Class Ranorex.Core.Tracing Namespace