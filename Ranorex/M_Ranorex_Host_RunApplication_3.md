# Host.RunApplication Method (String, String, String, Boolean)

> **Summary:** Runs an application with the specified filename, passing the specified arguments and setting the specified working directory.


| | HostRunApplication Method (String, String, String, Boolean) |
|---|---|

 
> **Summary:** Runs an application with the specified filename, passing the specified arguments and setting the specified working directory.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic int RunApplication(
	string fileName,
	string arguments,
	string workingDirectory,
	bool maximized
)Public Function RunApplication ( 
	fileName As String,
	arguments As String,
	workingDirectory As String,
	maximized As Boolean
) As Integer
```

 
#### Parameters
 fileName Type: System String 
 The name of the application to run. arguments Type: System String 
 The arguments to pass to the application on startup. workingDirectory Type: System String 
 The working directory to use for the started application. maximized Type: System Boolean 
 Specifies whether the application should be started with a normal or maximized main window. 
#### Return Value
 Type: Int32 
 The process ID of the started application. Exceptions 
| Exception | Condition |
|---|---|
| [RanorexException](T_Ranorex_RanorexException.md) | Thrown if the application cannot be started. |

 Remarks Using an AppUserModelId (familyName!appName) instead of a file name activates a Windows 8 App instead. See Also 
#### Reference
 Host Class RunApplication Overload Ranorex Namespace