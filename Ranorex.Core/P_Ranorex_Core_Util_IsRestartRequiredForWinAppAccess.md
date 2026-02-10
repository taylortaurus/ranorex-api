# Util.IsRestartRequiredForWinAppAccess Property

> **Summary:** Gets a value indicating whether a restart is required to access Windows apps.


| | UtilIsRestartRequiredForWinAppAccess Property |
|---|---|

 
> **Summary:** Gets a value indicating whether a restart is required to access Windows apps.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static bool IsRestartRequiredForWinAppAccess { get; }Public Shared ReadOnly Property IsRestartRequiredForWinAppAccess As Boolean
	Get
```

 
#### Property Value
 Type: Boolean Remarks If this property returns true , the current process does not have the required privileges to access Windows apps. You can get the those privileges by calling the RestartWithUiAccess method like in the example below. Examples The following code checks for the privileges to access Windows apps and restarts the executable in order to get those privileges: 
```csharp
Copyif (Ranorex.Core.Util.IsRestartRequiredForWinAppAccess)
 return Ranorex.Core.Util.RestartWithUiAccess();
```

 See Also 
#### Reference
 Util Class Ranorex.Core Namespace