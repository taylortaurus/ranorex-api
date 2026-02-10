# Host.GetApplicationForm Method (Process, Duration)

> **Summary:** Gets the main Form of a process.


| | HostGetApplicationForm Method (Process, Duration) |
|---|---|

 
> **Summary:** Gets the main [Form](T_Ranorex_Form.md) of a process.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Form GetApplicationForm(
	Process process,
	Duration timeout
)Public Function GetApplicationForm ( 
	process As Process,
	timeout As Duration
) As Form
```

 
#### Parameters
 process Type: System.Diagnostics Process 
 The process to get the main Form from. timeout Type: Ranorex Duration 
 The time to keep searching for a Form instance belonging to the process . 
#### Return Value
 Type: Form 
 A Form belonging to the specified Process . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If process is null . |
| [RanorexException](T_Ranorex_RanorexException.md) | If getting the process Id from process fails. |
| [ElementNotFoundException](T_Ranorex_ElementNotFoundException.md) | If no [Form](T_Ranorex_Form.md) belonging to the specified process is found within the timeout . |

 Remarks If more Form instances are found for the process, the last Form found is returned (to avoid popups). See Also 
#### Reference
 Host Class GetApplicationForm Overload Ranorex Namespace