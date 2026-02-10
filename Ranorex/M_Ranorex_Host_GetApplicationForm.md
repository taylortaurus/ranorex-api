# Host.GetApplicationForm Method (Process)

> **Summary:** Gets the main Form of a process.


| | HostGetApplicationForm Method (Process) |
|---|---|

 
> **Summary:** Gets the main [Form](T_Ranorex_Form.md) of a process.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Form GetApplicationForm(
	Process process
)Public Function GetApplicationForm ( 
	process As Process
) As Form
```

 
#### Parameters
 process Type: System.Diagnostics Process 
 The process to get the main Form from. 
#### Return Value
 Type: Form 
 A Form belonging to the specified Process . Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If process is null . |
| [RanorexException](T_Ranorex_RanorexException.md) | If getting the process Id from process fails. |
| [ElementNotFoundException](T_Ranorex_ElementNotFoundException.md) | If no [Form](T_Ranorex_Form.md) belonging to the specified process is found within the [DefaultSearchTimeout](P_Ranorex_Adapter_DefaultSearchTimeout.md). |

 Remarks If more Form instances are found for the process, the last Form found is returned (to avoid popups). See Also 
#### Reference
 Host Class GetApplicationForm Overload Ranorex Namespace