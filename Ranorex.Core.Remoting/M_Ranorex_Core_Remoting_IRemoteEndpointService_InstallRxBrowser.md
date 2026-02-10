# IRemoteEndpointService.InstallRxBrowser Method

> **Summary:** Deploys browser app to device.


| | IRemoteEndpointServiceInstallRxBrowser Method |
|---|---|

 
> **Summary:** Deploys browser app to device.
 Namespace: Ranorex.Core.Remoting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyvoid InstallRxBrowser(
	IRemoteEndpointInformation info,
	DeployProcessChangedDelegate progress,
	Action<Exception> onFailed
)Sub InstallRxBrowser ( 
	info As IRemoteEndpointInformation,
	progress As DeployProcessChangedDelegate,
	onFailed As Action(Of Exception)
)
```

 
#### Parameters
 info Type: IRemoteEndpointInformation 
 Device information progress Type: DeployProcessChangedDelegate 
 Progress changed delegate onFailed Type: System Action Exception 
 Action delegate being invoked if an exception occurs. See Also 
#### Reference
 IRemoteEndpointService Interface Ranorex.Core.Remoting Namespace