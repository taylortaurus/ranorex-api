# Watchdog Constructor (Object, Duration, Thread)

> **Summary:** Constructs a new instance.


| | Watchdog Constructor (Object, Duration, Thread) |
|---|---|

 
> **Summary:** Constructs a new instance.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Watchdog(
	Object state,
	Duration timeout,
	Thread watchedThread
)Public Sub New ( 
	state As Object,
	timeout As Duration,
	watchedThread As Thread
)
```

 
#### Parameters
 state Type: System Object 
 Specifies the value of the ExceptionState property of the ThreadAbortException that is raised when the WatchedThread is aborted. timeout Type: Ranorex Duration 
 Specifies the timeout after which the WatchedThread is aborted. watchedThread Type: System.Threading Thread 
 The watched thread. See Also 
#### Reference
 Watchdog Class Watchdog Overload Ranorex.Core Namespace