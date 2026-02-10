# Host.GetApplicationForm Method (Int32, Duration)

> **Summary:** Gets the main Form of a process.


| | HostGetApplicationForm Method (Int32, Duration) |
|---|---|

 
> **Summary:** Gets the main [Form](T_Ranorex_Form.md) of a process.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Form GetApplicationForm(
	int processId,
	Duration timeout
)Public Function GetApplicationForm ( 
	processId As Integer,
	timeout As Duration
) As Form
```

 
#### Parameters
 processId Type: System Int32 
 The ID of the process to get the main Form from. timeout Type: Ranorex Duration 
 The time to keep searching for a Form instance belonging to the process. 
#### Return Value
 Type: Form 
 A Form belonging to the specified process ID. Exceptions 
| Exception | Condition |
|---|---|
| [ElementNotFoundException](T_Ranorex_ElementNotFoundException.md) | If no [Form](T_Ranorex_Form.md) belonging to the specified process ID is found within the timeout . |

 Remarks If more Form instances are found for the process ID, the last Form found is returned (to avoid popups). See Also 
#### Reference
 Host Class GetApplicationForm Overload Ranorex Namespace