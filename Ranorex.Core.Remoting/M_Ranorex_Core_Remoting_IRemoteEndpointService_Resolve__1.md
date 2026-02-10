# IRemoteEndpointService.Resolve(T) Method

> **Summary:** Resolves a service.


| | IRemoteEndpointServiceResolveT Method |
|---|---|

 
> **Summary:** Resolves a service.
 Namespace: Ranorex.Core.Remoting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyT Resolve<T>()
Function Resolve(Of T) As T
```

 
#### Type Parameters
 T The type of service to resolve. 
#### Return Value
 Type: T 
 A instance for the specified service type. Supported types are IDeviceDiscoveryServiceFactory Exceptions 
| Exception | Condition |
|---|---|
| [InvalidOperationException](https://docs.microsoft.com/dotnet/api/system.invalidoperationexception) | When resolving the service fails. |

 See Also 
#### Reference
 IRemoteEndpointService Interface Ranorex.Core.Remoting Namespace