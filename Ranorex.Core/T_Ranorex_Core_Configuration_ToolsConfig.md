# Configuration.ToolsConfig Class

> **Summary:** A collection of configuration parameters that apply to all Ranorex tools.


| | ConfigurationToolsConfig Class |
|---|---|

 
> **Summary:** A collection of configuration parameters that apply to all Ranorex tools.
 Inheritance Hierarchy System Object 
 Ranorex.Core Configuration AbstractConfig 
 Ranorex.Core Configuration ToolsConfig 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class ToolsConfig : ConfigurationAbstractConfigPublic Class ToolsConfig
	Inherits ConfigurationAbstractConfig
```

 
The Configuration ToolsConfig type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [DisableAllExpensiveFlavorAttributes](P_Ranorex_Core_Configuration_ToolsConfig_DisableAllExpensiveFlavorAttributes.md) | Gets or sets a value indicating whether expensive flavor attributes should be disabled in the Ranorex tools. |
| | [IgnoredDialogs](P_Ranorex_Core_Configuration_ToolsConfig_IgnoredDialogs.md) | Gets or sets the names of dialogs that should not be shown again by Ranorex tools. |
| | [IgnoredTechnologyLimitations](P_Ranorex_Core_Configuration_ToolsConfig_IgnoredTechnologyLimitations.md) | Gets or sets the names of ignored flavor limitations, i.e. limitations which are not displayed by Ranorex applications. |
| | [InvalidFileNames](P_Ranorex_Core_Configuration_ToolsConfig_InvalidFileNames.md) | Gets an Array of strings which are invalid filenames. These are checked when you create a new file or rename an existing file inside Ranorex Studio. |
| | [SyncRepoSelectionWithSpy](P_Ranorex_Core_Configuration_ToolsConfig_SyncRepoSelectionWithSpy.md) | Get or sets a value indicating whether the selected repository element in Studio should be synchronized with the selected element in spy. |
| | [UseUiaLauncher](P_Ranorex_Core_Configuration_ToolsConfig_UseUiaLauncher.md) | Gets or sets a value indicating whether the Ranorex tools should use the UiaLauncher component on Windows 8 (and higher) to enable access to Windows apps for processes started by the tools, e.g. when replaying recordings. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top Fields 
| | Name | Description |
|---|---|---|
| | [conf](F_Ranorex_Core_Configuration_AbstractConfig_conf.md) | The [Configuration](T_Ranorex_Core_Configuration.md) the wrapper class should provide access to. (Inherited from [Configuration AbstractConfig](T_Ranorex_Core_Configuration_AbstractConfig.md).) |

 Top See Also 
#### Reference
 Ranorex.Core Namespace