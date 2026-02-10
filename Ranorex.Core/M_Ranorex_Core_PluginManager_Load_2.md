# PluginManager.Load Method (String, String)

> **Summary:** Loads plugins from an assembly.


| | PluginManagerLoad Method (String, String) |
|---|---|

 
> **Summary:** Loads plugins from an assembly.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic int Load(
	string assemblyPath,
	string typeName
)Public Function Load ( 
	assemblyPath As String,
	typeName As String
) As Integer
```

 
#### Parameters
 assemblyPath Type: System String 
 The file name of the assembly which contains the plugin(s). typeName Type: System String 
 The full type name of the plugin to load or null to load all plugins in the assembly. 
#### Return Value
 Type: Int32 
 The number of newly loaded plugins. Exceptions 
| Exception | Condition |
|---|---|
| [RanorexCoreException](T_Ranorex_Core_RanorexCoreException.md) | If the assembly or type cannot be found or if loading a plugin type fails. |

 See Also 
#### Reference
 PluginManager Class Load Overload Ranorex.Core Namespace