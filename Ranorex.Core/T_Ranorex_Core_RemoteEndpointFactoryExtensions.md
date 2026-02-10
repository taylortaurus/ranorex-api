# RemoteEndpointFactoryExtensions Class

> **Summary:** Extends RemoteEndpointFactory with operations to handle WebDriver endpoints.


| | RemoteEndpointFactoryExtensions Class |
|---|---|

 
> **Summary:** Extends [RemoteEndpointFactory](T_Ranorex_Core_RemoteEndpointFactory.md) with operations to handle WebDriver endpoints.
 Inheritance Hierarchy System Object 
 Ranorex.Core RemoteEndpointFactoryExtensions 
 Namespace: Ranorex.Core 
 Assemblies: Ranorex.Plugin.Mobile (in Ranorex.Plugin.Mobile.dll) Version: 10.7.0+git.0745daae 
 Ranorex.Plugin.WebDriver (in Ranorex.Plugin.WebDriver.dll) Version: 10.7.0+git.0745daae 
 Syntax 
```csharp
C#VBCopypublic static class RemoteEndpointFactoryExtensions<ExtensionAttribute>
Public NotInheritable Class RemoteEndpointFactoryExtensions
```

 
The RemoteEndpointFactoryExtensions type exposes the following members.
 Methods 
| | Name | Description |
|---|---|---|
| | [CreateMobileEndpoint](M_Ranorex_Core_RemoteEndpointFactoryExtensions_CreateMobileEndpoint.md) | Creates a new Mobile endpoint. Override for session time endpoint with same name. Changes root to localhost if endpoint is root. |
| | [CreateTransientWebDriverEndpoint](M_Ranorex_Core_RemoteEndpointFactoryExtensions_CreateTransientWebDriverEndpoint.md) | Creates a new WebDriver endpoint. This endpoint exists for the current automation session and will not be persisted. |
| | [GetAllMobileEndpoints(RemoteEndpointFactory)](M_Ranorex_Core_RemoteEndpointFactoryExtensions_GetAllMobileEndpoints.md) | Gets all existing endpoints. |
| | [GetAllMobileEndpoints(RemoteEndpointFactory, String)](M_Ranorex_Core_RemoteEndpointFactoryExtensions_GetAllMobileEndpoints_1.md) | |
| | [GetAllWebDriverEndpoints](M_Ranorex_Core_RemoteEndpointFactoryExtensions_GetAllWebDriverEndpoints.md) | Gets all existing WebDriver endpoints. |

 Top See Also 
#### Reference
 Ranorex.Core Namespace