# Host.ActivateWindowsApp Method (String, String, String)

> **Summary:** Activates the windows app with the specified app user model ID and arguments.


| | HostActivateWindowsApp Method (String, String, String) |
|---|---|

 
> **Summary:** Activates the windows app with the specified app user model ID and arguments.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void ActivateWindowsApp(
	string appId,
	string appFamilyName,
	string arguments
)Public Sub ActivateWindowsApp ( 
	appId As String,
	appFamilyName As String,
	arguments As String
)
```

 
#### Parameters
 appId Type: System String 
 The ID of the app. appFamilyName Type: System String 
 The family name of the app. arguments Type: System String 
 Arguments passed to the app on activation. Depending on the implementation of the app, these arguments may only be available when the app is currently not running. Remarks To automate Windows apps a process needs to be elevated, however, Windows apps can only be activated from a non-elevated process. Therefore, This methods starts a new non-elevated process that activates the Windows app. 
A timeout of one minute is used (see [ActivateWindowsApp(String, String, Duration)](M_Ranorex_Host_ActivateWindowsApp_1.md)).
 See Also 
#### Reference
 Host Class ActivateWindowsApp Overload Ranorex Namespace