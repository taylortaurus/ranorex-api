# Host.RunApplication Method (String)

> **Summary:** Runs an application with the specified filename.


| | HostRunApplication Method (String) |
|---|---|

 
> **Summary:** Runs an application with the specified filename.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic int RunApplication(
	string fileName
)Public Function RunApplication ( 
	fileName As String
) As Integer
```

 
#### Parameters
 fileName Type: System String 
 The file name of the application to run. 
#### Return Value
 Type: Int32 
 The process ID of the started application. Exceptions 
| Exception | Condition |
|---|---|
| [RanorexException](T_Ranorex_RanorexException.md) | Thrown if the application cannot be started. |

 Remarks Using an AppUserModelId (familyName!appName) instead of a file name activates a Windows 8 App instead. See Also 
#### Reference
 Host Class RunApplication Overload Ranorex Namespace