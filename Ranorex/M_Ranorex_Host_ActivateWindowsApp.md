# Host.ActivateWindowsApp Method (String, String)

> **Summary:** Activates the windows app with the specified app user model ID.


| | HostActivateWindowsApp Method (String, String) |
|---|---|

 
> **Summary:** Activates the windows app with the specified app user model ID.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void ActivateWindowsApp(
	string appId,
	string appFamilyName
)Public Sub ActivateWindowsApp ( 
	appId As String,
	appFamilyName As String
)
```

 
#### Parameters
 appId Type: System String 
 The ID of the app. appFamilyName Type: System String 
 The family name of the app. Remarks A timeout of one minute is used (see ActivateWindowsApp(String, String, Duration) ). See Also 
#### Reference
 Host Class ActivateWindowsApp Overload Ranorex Namespace