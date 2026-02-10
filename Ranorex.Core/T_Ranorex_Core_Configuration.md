# Configuration Class

> **Summary:** Contains Ranorex configuration settings.


| | Configuration Class |
|---|---|

 
> **Summary:** Contains Ranorex configuration settings.
 Inheritance Hierarchy System Object 
 Ranorex.Core Configuration 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class ConfigurationPublic Class Configuration
```

 
The Configuration type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [Configuration](M_Ranorex_Core_Configuration__ctor.md) | Initializes a new instance of the Configuration class. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [Adapter](P_Ranorex_Core_Configuration_Adapter.md) | Gets the collection of configuration parameters for the [Adapter](../Ranorex/T_Ranorex_Adapter.md) class. |
| | [Current](P_Ranorex_Core_Configuration_Current.md) | Gets or sets the current configuration instance. |
| | [CustomConfigurationParameters](P_Ranorex_Core_Configuration_CustomConfigurationParameters.md) | Gets a list of all registered custom configuration parameters (see [Register(Configuration CustomConfigurationParam)](M_Ranorex_Core_Configuration_Register.md)). |
| | [Dirty](P_Ranorex_Core_Configuration_Dirty.md) | Gets a value indicating whether any of the configuration parameter values have changed since the last load/save. |
| | [EffectiveDataSetDialog](P_Ranorex_Core_Configuration_EffectiveDataSetDialog.md) | Gets the collection of configuration parameters for the EffectiveDataSetDialog. |
| | [GlobalDefaults](P_Ranorex_Core_Configuration_GlobalDefaults.md) | Gets the global defaults that are hard-coded default values set by Ranorex. |
| | [Imaging](P_Ranorex_Core_Configuration_Imaging.md) | Gets the collection of configuration parameters for [Imaging](../Ranorex/T_Ranorex_Imaging.md) operations. |
| | [Input](P_Ranorex_Core_Configuration_Input.md) | Gets the collection of configuration parameters for keyboard/mouse input. |
| | [Item](P_Ranorex_Core_Configuration_Item.md) | Gets or sets a parameter by name. |
| | [Keyboard](P_Ranorex_Core_Configuration_Keyboard.md) | Gets the collection of configuration parameters for the [Keyboard](../Ranorex/T_Ranorex_Keyboard.md) class. |
| | [KeyValueStore](P_Ranorex_Core_Configuration_KeyValueStore.md) | Gets the collection of configuration parameters for the TestCasePropertyDialog. |
| | [ManageMobileDevicesForm](P_Ranorex_Core_Configuration_ManageMobileDevicesForm.md) | Gets the collection of configuration parameters for the ManageMobileDevicesForm. |
| | [Parent](P_Ranorex_Core_Configuration_Parent.md) | Gets the parent configuration. |
| | [Plugins](P_Ranorex_Core_Configuration_Plugins.md) | Gets the collection of configuration parameters that are specific to Ranorex plugins. |
| | [Pointer](P_Ranorex_Core_Configuration_Pointer.md) | Gets the collection of configuration parameters for the [Mouse](../Ranorex/T_Ranorex_Mouse.md) and Ranorex.Core.Touch classes. |
| | [Recorder](P_Ranorex_Core_Configuration_Recorder.md) | Gets the collection of recorder configuration parameters. |
| | [Report](P_Ranorex_Core_Configuration_Report.md) | Gets the collection of configuration parameters that apply to all Ranorex tools. |
| | [Repository](P_Ranorex_Core_Configuration_Repository.md) | Gets the collection of repository configuration parameters. |
| | [RxPath](P_Ranorex_Core_Configuration_RxPath.md) | Gets the collection of configuration parameters for the [RxPath](T_Ranorex_Core_RxPath.md) class. |
| | [Spy](P_Ranorex_Core_Configuration_Spy.md) | Gets the collection of configuration parameters for the Spy application. |
| | [SqlConnector](P_Ranorex_Core_Configuration_SqlConnector.md) | Gets the configuration parameters for the SqlConnector Configuration. |
| | [TestCasePropertyDialog](P_Ranorex_Core_Configuration_TestCasePropertyDialog.md) | Gets the collection of configuration parameters for the TestCasePropertyDialog. |
| | [Tools](P_Ranorex_Core_Configuration_Tools.md) | Gets the collection of configuration parameters that apply to all Ranorex tools. |
| | [UserSettingsFilename](P_Ranorex_Core_Configuration_UserSettingsFilename.md) | The name of the file where the current user configuration settings are stored. |
| | [Validation](P_Ranorex_Core_Configuration_Validation.md) | Gets the collection of configuration parameters for [Validate](../Ranorex/T_Ranorex_Validate.md) operations. |
| | [VariableStoreEditorForm](P_Ranorex_Core_Configuration_VariableStoreEditorForm.md) | Gets the collection of configuration parameters for the VariableStoreEditorForm. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [CreateFromFile](M_Ranorex_Core_Configuration_CreateFromFile.md) | Creates a configuration instance from an XML file. |
| | [CreateFromXml](M_Ranorex_Core_Configuration_CreateFromXml.md) | Creates a configuration instance from an XML representation. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Export](M_Ranorex_Core_Configuration_Export.md) | Exports the [Current](P_Ranorex_Core_Configuration_Current.md) configuration to the specified file. |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Get T ](M_Ranorex_Core_Configuration_Get__1.md) | Gets a configuration parameter by specifying a name and a target type. |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [HandleCommandLineArguments](M_Ranorex_Core_Configuration_HandleCommandLineArguments.md) | Handles the command line arguments passed when the process was started. |
| | [Import](M_Ranorex_Core_Configuration_Import.md) | Imports the configuration from the specified file name and sets it to the [Current](P_Ranorex_Core_Configuration_Current.md) configuration. |
| | [LoadFromUserSettings(Configuration)](M_Ranorex_Core_Configuration_LoadFromUserSettings.md) | Creates a configuration instance from user settings (current user / application data). |
| | [LoadFromUserSettings(Configuration, Boolean)](M_Ranorex_Core_Configuration_LoadFromUserSettings_1.md) | Creates a configuration instance from user settings (current user / application data). |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Register](M_Ranorex_Core_Configuration_Register.md) | Registers a new custom configuration parameter. |
| | [SaveToUserSettings](M_Ranorex_Core_Configuration_SaveToUserSettings.md) | Stores the configuration to the user settings file. (current user / application data) |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToXmlNode](M_Ranorex_Core_Configuration_ToXmlNode.md) | Creates a XML node representing the parameters in the configuration instance. |
| | [TrySaveToUserSettings](M_Ranorex_Core_Configuration_TrySaveToUserSettings.md) | Tries to save the configuration by calling [SaveToUserSettings ](M_Ranorex_Core_Configuration_SaveToUserSettings.md) and catching and returning any exception thrown. |

 Top See Also 
#### Reference
 Ranorex.Core Namespace