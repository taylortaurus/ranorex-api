# CsvFileTraceWriter.TraceMisc Method

> **Summary:** Trace misc action.


| | CsvFileTraceWriterTraceMisc Method |
|---|---|

 
> **Summary:** Trace misc action.
 Namespace: Ranorex.Core.Tracing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void TraceMisc(
	IPerfInterval interval,
	string type,
	string extra
)Public Sub TraceMisc ( 
	interval As IPerfInterval,
	type As String,
	extra As String
)
```

 
#### Parameters
 interval Type: Ranorex.Core.Tracing IPerfInterval 
 The event time interval. type Type: System String 
 Event type. extra Type: System String 
 Optional additional event information. 
#### Implements
 ITraceWriter TraceMisc(IPerfInterval, String, String) 
 See Also 
#### Reference
 CsvFileTraceWriter Class Ranorex.Core.Tracing Namespace