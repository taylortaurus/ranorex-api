# Watchdog.CheckAbortSynchronous Method

> **Summary:** Can be called by the watched thread (and the watched thread only) to force the watchdog to check the timeout and consequently abort synchronously.


| | WatchdogCheckAbortSynchronous Method |
|---|---|

 
> **Summary:** Can be called by the watched thread (and the watched thread only) to force the watchdog to check the timeout and consequently abort synchronously.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void CheckAbortSynchronous()Public Sub CheckAbortSynchronous
```

 Exceptions 
| Exception | Condition |
|---|---|
| [InvalidOperationException](https://docs.microsoft.com/dotnet/api/system.invalidoperationexception) | If this method is not executed by the [WatchedThread](P_Ranorex_Core_Watchdog_WatchedThread.md). |

 See Also 
#### Reference
 Watchdog Class Ranorex.Core Namespace