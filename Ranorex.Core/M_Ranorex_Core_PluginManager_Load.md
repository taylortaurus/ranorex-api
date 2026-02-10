# PluginManager.Load Method (Plugin)

> **Summary:** Loads the specified plugin instance.


| | PluginManagerLoad Method (Plugin) |
|---|---|

 
> **Summary:** Loads the specified plugin instance.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void Load(
	Plugin plugin
)Public Sub Load ( 
	plugin As Plugin
)
```

 
#### Parameters
 plugin Type: Ranorex.Core Plugin 
 An uninitialized plugin instance. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If plugin is null . |
| [RanorexCoreException](T_Ranorex_Core_RanorexCoreException.md) | If a plugin with the same name is already loaded or initializing the plugin fails. |

 See Also 
#### Reference
 PluginManager Class Load Overload Ranorex.Core Namespace