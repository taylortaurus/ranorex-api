# IRemoteEndpointService.AddDevice Method (String, RemotePlatform, RemoteConnectionType, String, Int32, Int32)

> **Summary:** Add a device temporary for this session.


| | IRemoteEndpointServiceAddDevice Method (String, RemotePlatform, RemoteConnectionType, String, Int32, Int32) |
|---|---|

 
> **Summary:** Add a device temporary for this session.
 Namespace: Ranorex.Core.Remoting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyIRemoteEndpoint AddDevice(
	string name,
	RemotePlatform platform,
	RemoteConnectionType type,
	string address,
	int devicePort,
	int discoveryPort
)Function AddDevice ( 
	name As String,
	platform As RemotePlatform,
	type As RemoteConnectionType,
	address As String,
	devicePort As Integer,
	discoveryPort As Integer
) As IRemoteEndpoint
```

 
#### Parameters
 name Type: System String 
 Device name platform Type: RemotePlatform 
 Device platform (e.g. Android) type Type: RemoteConnectionType 
 Connection type (e.g. Usb) address Type: System String 
 Device identification address. (e.g. IP-Address of network connections; device serial for usb connections) devicePort Type: System Int32 
 Device TCP port 0..65535, default value is 31000. It should be the same as in Ranorex Services application. discoveryPort Type: System Int32 
 Discovery UDP port 0..65535, default value is 31000. It should be the same as in Ranorex Services application. 
#### Return Value
 Type: IRemoteEndpoint 
 New endpoint instance See Also 
#### Reference
 IRemoteEndpointService Interface AddDevice Overload Ranorex.Core.Remoting Namespace