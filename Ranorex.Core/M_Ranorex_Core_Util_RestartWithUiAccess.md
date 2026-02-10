# Util.RestartWithUiAccess Method

> **Summary:** Restarts the current executable with UI access privileges. Those privileges are required to access Windows apps.


| | UtilRestartWithUiAccess Method |
|---|---|

 
> **Summary:** Restarts the current executable with UI access privileges. Those privileges are required to access Windows apps.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static int RestartWithUiAccess()Public Shared Function RestartWithUiAccess As Integer
```

 
#### Return Value
 Type: Int32 
 The exit code returned by the current executable. Remarks If the current process does not have UI access privileges, you can call this method to restart the current executable with UI privileges. The executable will be restarted using the Ranorex.UiaLauncher which thereby provides the required privileges to e.g. access Windows apps. Examples The following code checks for the privileges to access Windows apps and restarts the executable in order to get those privileges: 
```csharp
Copyif (Ranorex.Core.Util.IsRestartRequiredForWinAppAccess)
 return Ranorex.Core.Util.RestartWithUiAccess();
```

 See Also 
#### Reference
 Util Class Ranorex.Core Namespace