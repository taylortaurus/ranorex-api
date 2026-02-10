# PerfTracing.TraceRepoFolder Method

> **Summary:** Traces performance information related to a repository folder.


| | PerfTracingTraceRepoFolder Method |
|---|---|

 
> **Summary:** Traces performance information related to a repository folder.
 Namespace: Ranorex.Core.Tracing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void TraceRepoFolder(
	IPerfInterval interval,
	RepoGenBaseFolder folder,
	Duration actualSearchTime,
	int iters,
	bool success
)Public Shared Sub TraceRepoFolder ( 
	interval As IPerfInterval,
	folder As RepoGenBaseFolder,
	actualSearchTime As Duration,
	iters As Integer,
	success As Boolean
)
```

 
#### Parameters
 interval Type: Ranorex.Core.Tracing IPerfInterval 
 The performance interval to trace. folder Type: Ranorex.Core.Repository RepoGenBaseFolder 
 The repository folder to trace. actualSearchTime Type: Ranorex Duration 
 The actual time spent searching for folder. iters Type: System Int32 
 Number of iterations needed for finding the folder. success Type: System Boolean 
 Whether the search operation was a success or not. See Also 
#### Reference
 PerfTracing Class Ranorex.Core.Tracing Namespace