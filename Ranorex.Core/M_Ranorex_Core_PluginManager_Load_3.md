# PluginManager.Load Method (Type)

> **Summary:** Instantiates and loads the specified plugin type.


| | PluginManagerLoad Method (Type) |
|---|---|

 
> **Summary:** Instantiates and loads the specified plugin type.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void Load(
	Type pluginType
)Public Sub Load ( 
	pluginType As Type
)
```

 
#### Parameters
 pluginType Type: System Type 
 The type of a plugin. Exceptions 
| Exception | Condition |
|---|---|
| [RanorexCoreException](T_Ranorex_Core_RanorexCoreException.md) | If instantiating the type or loading the instantiated plugin fails. |

 See Also 
#### Reference
 PluginManager Class Load Overload Ranorex.Core Namespace