# CsvFileTraceWriter.TraceRepoEntry Method

> **Summary:** Trace repository timing information.


| | CsvFileTraceWriterTraceRepoEntry Method |
|---|---|

 
> **Summary:** Trace repository timing information.
 Namespace: Ranorex.Core.Tracing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void TraceRepoEntry(
	IPerfInterval interval,
	string name,
	string id,
	string path,
	int timeout,
	int iters,
	int lastSearchTime,
	bool success
)Public Sub TraceRepoEntry ( 
	interval As IPerfInterval,
	name As String,
	id As String,
	path As String,
	timeout As Integer,
	iters As Integer,
	lastSearchTime As Integer,
	success As Boolean
)
```

 
#### Parameters
 interval Type: Ranorex.Core.Tracing IPerfInterval 
 The event time interval. name Type: System String 
 Full repository entry name. id Type: System String 
 Repository entry id. path Type: System String 
 Absolute repository entry path. timeout Type: System Int32 
 Repository entry search timeout. iters Type: System Int32 
 Search iterations for repo searches with timeout. lastSearchTime Type: System Int32 
 Search time for last successful search iteration (ms). success Type: System Boolean 
 Search success. 
#### Implements
 ITraceWriter TraceRepoEntry(IPerfInterval, String, String, String, Int32, Int32, Int32, Boolean) 
 See Also 
#### Reference
 CsvFileTraceWriter Class Ranorex.Core.Tracing Namespace