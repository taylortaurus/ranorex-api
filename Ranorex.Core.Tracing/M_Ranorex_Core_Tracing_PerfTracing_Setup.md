# PerfTracing.Setup Method

> **Summary:** Setup and activate performance tracing using a custom trace writer.


| | PerfTracingSetup Method |
|---|---|

 
> **Summary:** Setup and activate performance tracing using a custom trace writer.
 Namespace: Ranorex.Core.Tracing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Setup(
	ITraceWriter customWriter,
	PerfTracers tracers
)Public Shared Sub Setup ( 
	customWriter As ITraceWriter,
	tracers As PerfTracers
)
```

 
#### Parameters
 customWriter Type: Ranorex.Core.Tracing ITraceWriter 
 A custom trace writer implementing ITraceWriter. tracers Type: Ranorex.Core.Tracing PerfTracers 
 The tracers to activate. See Also 
#### Reference
 PerfTracing Class Ranorex.Core.Tracing Namespace