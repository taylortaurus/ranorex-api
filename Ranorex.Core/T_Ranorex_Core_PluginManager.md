# PluginManager Class

> **Summary:** The singleton which manages the Ranorex Core plugins.


| | PluginManager Class |
|---|---|

 
> **Summary:** The singleton which manages the Ranorex Core plugins.
 Inheritance Hierarchy System Object 
 System MarshalByRefObject 
 Ranorex.Core PluginManager 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class PluginManager : MarshalByRefObjectPublic Class PluginManager
	Inherits MarshalByRefObject
```

 
The PluginManager type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [DefaultPluginsLoaded](P_Ranorex_Core_PluginManager_DefaultPluginsLoaded.md) | Gets a value indicating whether the default plugins have been loaded. |
| | [Instance](P_Ranorex_Core_PluginManager_Instance.md) | The plugin manager instance. |
| | [LoadedPlugins](P_Ranorex_Core_PluginManager_LoadedPlugins.md) | The loaded plugins. |
| | [SuppressLoadingOfDefaultPlugins](P_Ranorex_Core_PluginManager_SuppressLoadingOfDefaultPlugins.md) | Gets or sets a value specifying whether the loading of the default plugins is suppressed. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [CreateObjRef](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.createobjref#System_MarshalByRefObject_CreateObjRef_System_Type_) | Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetLifetimeService](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.getlifetimeservice#System_MarshalByRefObject_GetLifetimeService) | Retrieves the current lifetime service object that controls the lifetime policy for this instance. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [InitializeLifetimeService](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.initializelifetimeservice#System_MarshalByRefObject_InitializeLifetimeService) | Obtains a lifetime service object to control the lifetime policy for this instance. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [Load(String)](M_Ranorex_Core_PluginManager_Load_1.md) | Loads all plugins from a given assembly. |
| | [Load(Type)](M_Ranorex_Core_PluginManager_Load_3.md) | Instantiates and loads the specified plugin type. |
| | [Load(Plugin)](M_Ranorex_Core_PluginManager_Load.md) | Loads the specified plugin instance. |
| | [Load(String, String)](M_Ranorex_Core_PluginManager_Load_2.md) | Loads plugins from an assembly. |
| | [LoadDefaultPlugins](M_Ranorex_Core_PluginManager_LoadDefaultPlugins.md) | Performs the default steps for loading Ranorex plugins. |
| | [LoadPluginsFromDirectory ](M_Ranorex_Core_PluginManager_LoadPluginsFromDirectory.md) | Loads plugins from the directory of the currently executing assembly. |
| | [LoadPluginsFromDirectory(String)](M_Ranorex_Core_PluginManager_LoadPluginsFromDirectory_1.md) | Loads plugins from the specified directory. |
| | [MemberwiseClone ](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone(Boolean)](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject.memberwiseclone#System_MarshalByRefObject_MemberwiseClone_System_Boolean_) | Creates a shallow copy of the current [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject) object. (Inherited from [MarshalByRefObject](https://docs.microsoft.com/dotnet/api/system.marshalbyrefobject).) |
| | [OnPluginLoaded](M_Ranorex_Core_PluginManager_OnPluginLoaded.md) | Raises the [PluginLoaded](E_Ranorex_Core_PluginManager_PluginLoaded.md) event. |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top Events 
| | Name | Description |
|---|---|---|
| | [PluginLoaded](E_Ranorex_Core_PluginManager_PluginLoaded.md) | Occurs when a plugin is loaded. |

 Top See Also 
#### Reference
 Ranorex.Core Namespace