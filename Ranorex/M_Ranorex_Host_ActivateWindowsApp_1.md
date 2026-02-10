# Host.ActivateWindowsApp Method (String, String, Duration)

> **Summary:** Activates the windows app with the specified app user model ID.


| | HostActivateWindowsApp Method (String, String, Duration) |
|---|---|

 
> **Summary:** Activates the windows app with the specified app user model ID.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void ActivateWindowsApp(
	string appId,
	string appFamilyName,
	Duration timeout
)Public Sub ActivateWindowsApp ( 
	appId As String,
	appFamilyName As String,
	timeout As Duration
)
```

 
#### Parameters
 appId Type: System String 
 The ID of the app. appFamilyName Type: System String 
 The family name of the app. timeout Type: Ranorex Duration 
 A timeout specifying how long the app launcher process needs to stay open after activation of the app (see remarks). Remarks To automate Windows apps a process needs to be elevated, however, Windows apps can only be activated from a non-elevated process. Therefore, This methods starts a new non-elevated process that activates the Windows app. 
For some applications, the activation process needs to stay alive until the activated app is fully loaded. The timeout argument determines how long the activation process should stay alive after activating the Windows app.
 See Also 
#### Reference
 Host Class ActivateWindowsApp Overload Ranorex Namespace