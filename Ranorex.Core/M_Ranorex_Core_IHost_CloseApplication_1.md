# IHost.CloseApplication Method (Int32)

> **Summary:** Closes an application with the specified process ID by trying to close its main window.


| | IHostCloseApplication Method (Int32) |
|---|---|

 
> **Summary:** Closes an application with the specified process ID by trying to close its main window.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyvoid CloseApplication(
	int processId
)Sub CloseApplication ( 
	processId As Integer
)
```

 
#### Parameters
 processId Type: System Int32 
 The process ID of the application to close. Exceptions 
| Exception | Condition |
|---|---|
| [ElementNotFoundException](../Ranorex/T_Ranorex_ElementNotFoundException.md) | If no application is found. |

 See Also 
#### Reference
 IHost Interface CloseApplication Overload Ranorex.Core Namespace