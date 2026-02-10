# IPluginControl Interface

> **Summary:** Plugins can implement this class to add their own user controls into the ranorex core system. The plugin controls will be added in the plugins pad in the UserInterface of Ranorex Studio.


| | IPluginControl Interface |
|---|---|

 
> **Summary:** Plugins can implement this class to add their own user controls into the ranorex core system. The plugin controls will be added in the plugins pad in the UserInterface of Ranorex Studio.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic interface IPluginControl : IDisposablePublic Interface IPluginControl
	Inherits IDisposable
```

 
The IPluginControl type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [Control](P_Ranorex_Core_IPluginControl_Control.md) | The control that shall be embedded in the Core UI. |
| | [DisplayName](P_Ranorex_Core_IPluginControl_DisplayName.md) | A Title for the control. This title will also be displayed in the core UI as a header. |
| | [Show](P_Ranorex_Core_IPluginControl_Show.md) | Indicates if this control shall be displayed in the UI. If set to false the Ranorex core UI will hide the control otherwise it will be shown. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Dispose](https://docs.microsoft.com/dotnet/api/system.idisposable.dispose#System_IDisposable_Dispose) | Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. (Inherited from [IDisposable](https://docs.microsoft.com/dotnet/api/system.idisposable).) |
| | [UpdateControl](M_Ranorex_Core_IPluginControl_UpdateControl.md) | This method will be called by the Ranorex core sytem when a control update is required. The implementation has to update itself in this operation if appplicable. |

 Top Events 
| | Name | Description |
|---|---|---|
| | [ShowChangedEvent](E_Ranorex_Core_IPluginControl_ShowChangedEvent.md) | This event is triggered whenever the conrol changes its [Show](P_Ranorex_Core_IPluginControl_Show.md) property. |

 Top See Also 
#### Reference
 Ranorex.Core Namespace