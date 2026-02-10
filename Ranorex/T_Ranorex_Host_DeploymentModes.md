# Host.DeploymentModes Enumeration

> **Summary:** States how deployment shall be done.


| | HostDeploymentModes Enumeration |
|---|---|

 
> **Summary:** States how deployment shall be done.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic enum DeploymentModesPublic Enumeration DeploymentModes
```

 Members 
| | Member name | Value | Description |
|---|---|---|---|
| | WiFi | 0 | Deployment is done over the wireless network (RanorexService needs to be installed on the device). |
| | Usb | 1 | Deployment is done over USB cable. |
| | NoDeploy | 2 | No deployment is done, the APK file is instrumented only. |
| | Auto | 3 | Deployment is done using the connection mode for the device, i.e. which was used to add the device. |

 See Also 
#### Reference
 Ranorex Namespace