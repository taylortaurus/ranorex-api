# Host.MakeCurrentHost Method

> **Summary:** Activates the given host that will then be used as the new host.


| | HostMakeCurrentHost Method |
|---|---|

 
> **Summary:** Activates the given host that will then be used as the new host.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void MakeCurrentHost(
	string host
)Public Shared Sub MakeCurrentHost ( 
	host As String
)
```

 
#### Parameters
 host Type: System String 
 The host to activate. Null or whitespace only string will reset the current host to 'Localhost'. Remarks The current host will produce the root flavor element. Use AvailableHosts to to get a list of all available hosts. See Also 
#### Reference
 Host Class Ranorex Namespace