# Host.CurrentHost Property

> **Summary:** Gets the name of the current active host (automation root)


| | HostCurrentHost Property |
|---|---|

 
> **Summary:** Gets the name of the current active host (automation root)
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static string CurrentHost { get; }Public Shared ReadOnly Property CurrentHost As String
	Get
```

 
#### Property Value
 Type: String 
 Display name of the currently active host Remarks If a remote host is active the display name of that remote host will be returned. By default 'localhost' will be returned. See Also 
#### Reference
 Host Class Ranorex Namespace