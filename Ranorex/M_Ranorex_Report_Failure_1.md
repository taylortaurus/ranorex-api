# Report.Failure Method (String, String)

> **Summary:** Logs a logical failure (e.g. test step failure) message.


| | ReportFailure Method (String, String) |
|---|---|

 
> **Summary:** Logs a logical failure (e.g. test step failure) message.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Failure(
	string category,
	string message
)Public Shared Sub Failure ( 
	category As String,
	message As String
)
```

 
#### Parameters
 category Type: System String 
 The category name. message Type: System String 
 The message text. Remarks Calling this method marks the current test container as failed, but does not stop execution of the current module or test container. If you want the execution of the current module to stop immediately, call Fail(String) instead. See Also 
#### Reference
 Report Class Failure Overload Ranorex Namespace