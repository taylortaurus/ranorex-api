# Watchdog Constructor (Object, Duration)

> **Summary:** Constructs a new instance.


| | Watchdog Constructor (Object, Duration) |
|---|---|

 
> **Summary:** Constructs a new instance.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Watchdog(
	Object state,
	Duration timeout
)Public Sub New ( 
	state As Object,
	timeout As Duration
)
```

 
#### Parameters
 state Type: System Object 
 Specifies the value of the ExceptionState property of the ThreadAbortException that is raised when the WatchedThread is aborted. timeout Type: Ranorex Duration 
 Specifies the timeout after which the WatchedThread is aborted. Remarks The CurrentThread will be watched. See Also 
#### Reference
 Watchdog Class Watchdog Overload Ranorex.Core Namespace