# IRemoteEndpointService Interface

> **Summary:** Service to interact with remote endpoints like mobile devices.


| | IRemoteEndpointService Interface |
|---|---|

 
> **Summary:** Service to interact with remote endpoints like mobile devices.
 Namespace: Ranorex.Core.Remoting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic interface IRemoteEndpointServicePublic Interface IRemoteEndpointService
```

 
The IRemoteEndpointService type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [AllKnownEndpoints](P_Ranorex_Core_Remoting_IRemoteEndpointService_AllKnownEndpoints.md) | List of all enabled Endpoints |
| | [ConnectTimeout](P_Ranorex_Core_Remoting_IRemoteEndpointService_ConnectTimeout.md) | Configured connect timeout for remote endpoints. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [AddDevice(String, RemotePlatform, RemoteConnectionType, String)](M_Ranorex_Core_Remoting_IRemoteEndpointService_AddDevice.md) | Add a device temporary for this session. |
| | [AddDevice(String, RemotePlatform, RemoteConnectionType, String, Int32, Int32)](M_Ranorex_Core_Remoting_IRemoteEndpointService_AddDevice_1.md) | Add a device temporary for this session. |
| | [CreateControl T ](M_Ranorex_Core_Remoting_IRemoteEndpointService_CreateControl__1.md) | Creates Plugin control instances. Not recommended for public use. |
| | [Exists](M_Ranorex_Core_Remoting_IRemoteEndpointService_Exists.md) | Checks if an endpoint exists for given information. |
| | [GetByDisplayName](M_Ranorex_Core_Remoting_IRemoteEndpointService_GetByDisplayName.md) | Returns the endpoint with given display name if exists. |
| | [GetRemoteEndpointFromInfo](M_Ranorex_Core_Remoting_IRemoteEndpointService_GetRemoteEndpointFromInfo.md) | Returns the matching endpoint to an endpoint information object. |
| | [InstallRxBrowser](M_Ranorex_Core_Remoting_IRemoteEndpointService_InstallRxBrowser.md) | Deploys browser app to device. |
| | [Refresh](M_Ranorex_Core_Remoting_IRemoteEndpointService_Refresh.md) | Refreshes all endpoints. Reloads information and tries to connect endpoints. |
| | [Resolve T ](M_Ranorex_Core_Remoting_IRemoteEndpointService_Resolve__1.md) | Resolves a service. |

 Top Events 
| | Name | Description |
|---|---|---|
| | [EndpointsChangedEvent](E_Ranorex_Core_Remoting_IRemoteEndpointService_EndpointsChangedEvent.md) | Event that indicates status changes from endpoints. |

 Top See Also 
#### Reference
 Ranorex.Core.Remoting Namespace