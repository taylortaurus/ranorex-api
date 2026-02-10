# PerfTracing.SetupCsv Method

> **Summary:** Setup and activate performance tracing using a CSV file.


| | PerfTracingSetupCsv Method |
|---|---|

 
> **Summary:** Setup and activate performance tracing using a CSV file.
 Namespace: Ranorex.Core.Tracing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void SetupCsv(
	PerfTracers tracers,
	string baseDir = null,
	string csvSeparator = ","
)Public Shared Sub SetupCsv ( 
	tracers As PerfTracers,
	Optional baseDir As String = Nothing,
	Optional csvSeparator As String = ","
)
```

 
#### Parameters
 tracers Type: Ranorex.Core.Tracing PerfTracers 
 The tracers to activate. baseDir (Optional) Type: System String 
 The base directory for the trace files. csvSeparator (Optional) Type: System String 
 The separator character to use for CSV output. See Also 
#### Reference
 PerfTracing Class Ranorex.Core.Tracing Namespace