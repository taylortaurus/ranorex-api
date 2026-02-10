# FlavorPlugin Class

> **Summary:** Represents a plugin which provides new flavors and capabilities.


| | FlavorPlugin Class |
|---|---|

 
> **Summary:** Represents a plugin which provides new flavors and capabilities.
 Inheritance Hierarchy System Object 
 Ranorex.Core Descriptor 
 Ranorex.Core Plugin 
 Ranorex.Core FlavorPlugin 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic abstract class FlavorPlugin : PluginPublic MustInherit Class FlavorPlugin
	Inherits Plugin
```

 
The FlavorPlugin type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [FlavorPlugin(String, String, String, IList Capability , IList Flavor , IList LineageGlueRule , IList KeyValuePair String, Type )](M_Ranorex_Core_FlavorPlugin__ctor.md) | Constructs a flavor plugin. |
| | [FlavorPlugin(String, String, String, IList Capability , IList Flavor , IList LineageGlueRule , IList KeyValuePair String, Type , IList Configuration CustomConfigurationParam )](M_Ranorex_Core_FlavorPlugin__ctor_1.md) | Constructs a flavor plugin. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [AdapterTypes](P_Ranorex_Core_FlavorPlugin_AdapterTypes.md) | The list of adapter types provided by the plugin. |
| | [Capabilites](P_Ranorex_Core_FlavorPlugin_Capabilites.md) | The list of capabilities provided by the plugin. |
| | [ConfigurationParams](P_Ranorex_Core_FlavorPlugin_ConfigurationParams.md) | The list of configuration parameters provided by the plugin. |
| | [Description](P_Ranorex_Core_Descriptor_Description.md) | The description of instance the descriptor refers to. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [DisplayName](P_Ranorex_Core_Descriptor_DisplayName.md) | The name of the instance the descriptor refers to, with arbitrary casing. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [Flavors](P_Ranorex_Core_FlavorPlugin_Flavors.md) | The list of flavors provided by the plugin. |
| | [GlueRules](P_Ranorex_Core_FlavorPlugin_GlueRules.md) | The list of glue rules provided by the plugin. |
| | [Name](P_Ranorex_Core_Descriptor_Name.md) | The name of the instance the descriptor refers to. This is enforced to be lower-case. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [PluginControls](P_Ranorex_Core_FlavorPlugin_PluginControls.md) | Controls that the plugin requires to embed in the hosting application (Spy, Recorder, Wizard, Studio). It is not guaranteed to the plugin that these controls will always be visible in the UI, e.g. users could hide/disable them. |
| | [RequiredFlavorNames](P_Ranorex_Core_FlavorPlugin_RequiredFlavorNames.md) | The list of flavors required as a dependency by the plugin. |
| | [Url](P_Ranorex_Core_Plugin_Url.md) | An optional URL for a website containing plugin information. (Inherited from [Plugin](T_Ranorex_Core_Plugin.md).) |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [CompareTo](M_Ranorex_Core_Descriptor_CompareTo.md) | Compares the current descriptor with another descriptor. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [Equals(Object)](M_Ranorex_Core_Descriptor_Equals_1.md) | Determines whether the specified [Object](https://docs.microsoft.com/dotnet/api/system.object) is equal to this instance. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [Equals(Descriptor)](M_Ranorex_Core_Descriptor_Equals.md) | Indicates whether the current object is equal to another object of the same type. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](M_Ranorex_Core_Descriptor_GetHashCode.md) | Returns a hash code for this instance. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Initialize](M_Ranorex_Core_FlavorPlugin_Initialize.md) | Initializes the plugin. This automatically registers all flavors, caps, cap handlers and rules with the [ElementEngine](T_Ranorex_Core_ElementEngine.md). (Overrides [Plugin Initialize ](M_Ranorex_Core_Plugin_Initialize.md).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString](M_Ranorex_Core_Descriptor_ToString.md) | Creates a string representation. (Inherited from [Descriptor](T_Ranorex_Core_Descriptor.md).) |

 Top See Also 
#### Reference
 Ranorex.Core Namespace