# Host.CloseApplication Method (Int32, Duration)

> **Summary:** Closes an application with the specified process ID by trying to close its main window.


| | HostCloseApplication Method (Int32, Duration) |
|---|---|

 
> **Summary:** Closes an application with the specified process ID by trying to close its main window.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic bool CloseApplication(
	int processId,
	Duration gracePeriod
)Public Function CloseApplication ( 
	processId As Integer,
	gracePeriod As Duration
) As Boolean
```

 
#### Parameters
 processId Type: System Int32 
 The process ID of the application to close. gracePeriod Type: Ranorex Duration 
 A grace period before the process is killed (does not apply to mobile apps). 
#### Return Value
 Type: Boolean 
 Returns true if the application has closed within the grace period, otherwise false . 
#### Implements
 IHost CloseApplication(Int32, Duration) 
 Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentOutOfRangeException](https://docs.microsoft.com/dotnet/api/system.argumentoutofrangeexception) | If gracePeriod is negative. |

 Remarks Setting the grace period to zero causes the application's process not to be killed. See Also 
#### Reference
 Host Class CloseApplication Overload Ranorex Namespace