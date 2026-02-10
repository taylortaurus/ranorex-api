# PerfTracing.TraceRepoItem Method

> **Summary:** Traces performance information related to a repository item.


| | PerfTracingTraceRepoItem Method |
|---|---|

 
> **Summary:** Traces performance information related to a repository item.
 Namespace: Ranorex.Core.Tracing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void TraceRepoItem(
	IPerfInterval interval,
	RepoItemInfo item,
	Duration actualSearchTime,
	int iters,
	bool success
)Public Shared Sub TraceRepoItem ( 
	interval As IPerfInterval,
	item As RepoItemInfo,
	actualSearchTime As Duration,
	iters As Integer,
	success As Boolean
)
```

 
#### Parameters
 interval Type: Ranorex.Core.Tracing IPerfInterval 
 The performance interval to trace. item Type: Ranorex.Core.Repository RepoItemInfo 
 The repository item info to trace. actualSearchTime Type: Ranorex Duration 
 The actual time spent searching for item. iters Type: System Int32 
 Number of iterations needed for finding the item. success Type: System Boolean 
 Whether the search operation was a success or not. See Also 
#### Reference
 PerfTracing Class Ranorex.Core.Tracing Namespace