# PluginManager.Load Method (String)

> **Summary:** Loads all plugins from a given assembly.


| | PluginManagerLoad Method (String) |
|---|---|

 
> **Summary:** Loads all plugins from a given assembly.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic int Load(
	string assemblyPath
)Public Function Load ( 
	assemblyPath As String
) As Integer
```

 
#### Parameters
 assemblyPath Type: System String 
 The file name of the assembly which contains the plugin. 
#### Return Value
 Type: Int32 
 The number of newly loaded plugins. Exceptions 
| Exception | Condition |
|---|---|
| [RanorexCoreException](T_Ranorex_Core_RanorexCoreException.md) | If the assembly cannot be found. |

 See Also 
#### Reference
 PluginManager Class Load Overload Ranorex.Core Namespace