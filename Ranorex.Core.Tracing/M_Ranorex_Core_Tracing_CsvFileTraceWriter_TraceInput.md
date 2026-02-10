# CsvFileTraceWriter.TraceInput Method

> **Summary:** Trace input action information.


| | CsvFileTraceWriterTraceInput Method |
|---|---|

 
> **Summary:** Trace input action information.
 Namespace: Ranorex.Core.Tracing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void TraceInput(
	IPerfInterval interval,
	string device,
	string id,
	string name,
	string type,
	int repeats,
	int inputTime
)Public Sub TraceInput ( 
	interval As IPerfInterval,
	device As String,
	id As String,
	name As String,
	type As String,
	repeats As Integer,
	inputTime As Integer
)
```

 
#### Parameters
 interval Type: Ranorex.Core.Tracing IPerfInterval 
 The event time interval. device Type: System String 
 The input device name (mouse, keyboard, touch, ..). id Type: System String 
 (Optional) Repository entry id. name Type: System String 
 (Optional) Repository entry name. type Type: System String 
 Input type (up, down, click, press, sequence, ..). repeats Type: System Int32 
 Number of input action repeats (if applicable). inputTime Type: System Int32 
 The nominal time for the input action. 
#### Implements
 ITraceWriter TraceInput(IPerfInterval, String, String, String, String, Int32, Int32) 
 See Also 
#### Reference
 CsvFileTraceWriter Class Ranorex.Core.Tracing Namespace