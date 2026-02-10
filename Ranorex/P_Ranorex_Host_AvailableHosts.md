# Host.AvailableHosts Property

> **Summary:** Get available hosts.


| | HostAvailableHosts Property |
|---|---|

 
> **Summary:** Get available hosts.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static IEnumerable<string> AvailableHosts { get; }Public Shared ReadOnly Property AvailableHosts As IEnumerable(Of String)
	Get
```

 
#### Property Value
 Type: IEnumerable String Remarks The values returned represents all endpoints that can be set as the new element engine root. The first element in this collection will always be 'Localhost'. If there are other endpoints configured these will be appended at the end of the enumerable. The list is not sorted in any specific way. The endpoints returned by this property may change at any time. See Also 
#### Reference
 Host Class Ranorex Namespace