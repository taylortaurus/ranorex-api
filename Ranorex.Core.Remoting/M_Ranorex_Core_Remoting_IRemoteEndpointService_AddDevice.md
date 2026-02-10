# IRemoteEndpointService.AddDevice Method (String, RemotePlatform, RemoteConnectionType, String)

> **Summary:** Add a device temporary for this session.


| | IRemoteEndpointServiceAddDevice Method (String, RemotePlatform, RemoteConnectionType, String) |
|---|---|

 
> **Summary:** Add a device temporary for this session.
 Namespace: Ranorex.Core.Remoting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyIRemoteEndpoint AddDevice(
	string name,
	RemotePlatform platform,
	RemoteConnectionType type,
	string address
)Function AddDevice ( 
	name As String,
	platform As RemotePlatform,
	type As RemoteConnectionType,
	address As String
) As IRemoteEndpoint
```

 
#### Parameters
 name Type: System String 
 Device name platform Type: RemotePlatform 
 Device platform (e.g. Android) type Type: RemoteConnectionType 
 Connection type (e.g. Usb) address Type: System String 
 Device identification address. (e.g. IP-Address of network connections; device serial for usb connections) 
#### Return Value
 Type: IRemoteEndpoint 
 New endpoint instance See Also 
#### Reference
 IRemoteEndpointService Interface AddDevice Overload Ranorex.Core.Remoting Namespace