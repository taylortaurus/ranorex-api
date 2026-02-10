# IWebDriverEndpoint Interface

> **Summary:** An WebDriver endpoint


| | IWebDriverEndpoint Interface |
|---|---|

 
> **Summary:** An WebDriver endpoint
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Plugin.WebDriver (in Ranorex.Plugin.WebDriver.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic interface IWebDriverEndpoint : IRemoteEndpointPublic Interface IWebDriverEndpoint
	Inherits IRemoteEndpoint
```

 
The IWebDriverEndpoint type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [Configurations](P_Ranorex_Core_IWebDriverEndpoint_Configurations.md) | List of all configurations saved for this endpoint. |
| | [CurrentConfiguration](P_Ranorex_Core_IWebDriverEndpoint_CurrentConfiguration.md) | The configuration currently used by this endpoint. |
| | [DefaultConfiguration](P_Ranorex_Core_IWebDriverEndpoint_DefaultConfiguration.md) | The default configuration used by this endpoint if no other configuration is activated. |
| | [Disconnected](P_Ranorex_Core_IRemoteEndpoint_Disconnected.md) | Determines whether endpoint is disconnected or. (Inherited from [IRemoteEndpoint](T_Ranorex_Core_IRemoteEndpoint.md).) |
| | [DisplayName](P_Ranorex_Core_IRemoteEndpoint_DisplayName.md) | The display name of this endpoint (Inherited from [IRemoteEndpoint](T_Ranorex_Core_IRemoteEndpoint.md).) |
| | [DisplayText](P_Ranorex_Core_IRemoteEndpoint_DisplayText.md) | Readable summary of the endpoint. (Inherited from [IRemoteEndpoint](T_Ranorex_Core_IRemoteEndpoint.md).) |
| | [WebDrivers](P_Ranorex_Core_IWebDriverEndpoint_WebDrivers.md) | All WebDriver instances accessible by this endpoint. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [ActivateConfig](M_Ranorex_Core_IRemoteEndpoint_ActivateConfig.md) | Activates a given config string for the current host. (Inherited from [IRemoteEndpoint](T_Ranorex_Core_IRemoteEndpoint.md).) |
| | [ActivateConfiguration](M_Ranorex_Core_IWebDriverEndpoint_ActivateConfiguration.md) | Activates a configuration. |
| | [ConnectAsync](M_Ranorex_Core_IRemoteEndpoint_ConnectAsync.md) | Connects the endpoint. (Inherited from [IRemoteEndpoint](T_Ranorex_Core_IRemoteEndpoint.md).) |
| | [MakeCurrentHostAsync](M_Ranorex_Core_IRemoteEndpoint_MakeCurrentHostAsync.md) | Sets endpoint as current automation host. (Inherited from [IRemoteEndpoint](T_Ranorex_Core_IRemoteEndpoint.md).) |
| | [StartBrowser](M_Ranorex_Core_IWebDriverEndpoint_StartBrowser.md) | Opens a new browser and returns the web driver endpoint that can be used to automate that browser instance. |

 Top See Also 
#### Reference
 Ranorex.Core Namespace