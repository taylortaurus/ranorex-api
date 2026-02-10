# Configuration.RecorderConfig Class

> **Summary:** A collection of recording configuration parameters.


| | ConfigurationRecorderConfig Class |
|---|---|

 
> **Summary:** A collection of recording configuration parameters.
 Inheritance Hierarchy System Object 
 Ranorex.Core Configuration AbstractConfig 
 Ranorex.Core Configuration RecorderConfig 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class RecorderConfig : ConfigurationAbstractConfigPublic Class RecorderConfig
	Inherits ConfigurationAbstractConfig
```

 
The Configuration RecorderConfig type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [CoordinateMode](P_Ranorex_Core_Configuration_RecorderConfig_CoordinateMode.md) | Gets or sets a value indicating whether to record pixel-based or proportional (to element size) relative coordinates for each clicked element. |
| | [EnableCoordinates](P_Ranorex_Core_Configuration_RecorderConfig_EnableCoordinates.md) | Gets or sets a value indicating whether to record relative coordinates for each clicked element. |
| | [EnableHighlight](P_Ranorex_Core_Configuration_RecorderConfig_EnableHighlight.md) | Gets or sets a value indicating whether elements should be highlighted during recording. |
| | [EnableScreenshots](P_Ranorex_Core_Configuration_RecorderConfig_EnableScreenshots.md) | Gets or sets a value indicating whether screenshots should be made during recording. |
| | [EnableValidationWarnings](P_Ranorex_Core_Configuration_RecorderConfig_EnableValidationWarnings.md) | Gets or sets a value indicating whether record table validation warnings should be ignored/shown. |
| | [FormBounds](P_Ranorex_Core_Configuration_RecorderConfig_FormBounds.md) | Gets or sets the bounds of the recorder form at startup. |
| | [FormState](P_Ranorex_Core_Configuration_RecorderConfig_FormState.md) | Gets or sets the windows state of the recorder form at startup. |
| | [GeneratedCodeClassName](P_Ranorex_Core_Configuration_RecorderConfig_GeneratedCodeClassName.md) | Gets or sets the name of the class to use for generated recorder code. |
| | [GeneratedCodeLanguage](P_Ranorex_Core_Configuration_RecorderConfig_GeneratedCodeLanguage.md) | Gets or sets the default language for generated code. |
| | [GeneratedCodeNamespace](P_Ranorex_Core_Configuration_RecorderConfig_GeneratedCodeNamespace.md) | Gets or sets the namespace to use for generated recorder code. |
| | [KeyActionTime](P_Ranorex_Core_Configuration_RecorderConfig_KeyActionTime.md) | Gets or sets the default total action time for new keyboard-related recording items. |
| | [KeySequenceSplitTime](P_Ranorex_Core_Configuration_RecorderConfig_KeySequenceSplitTime.md) | Gets or sets the split time for key sequence generation. Key sequences are split up if pauses between key presses exceed this value. |
| | [MouseActionTime](P_Ranorex_Core_Configuration_RecorderConfig_MouseActionTime.md) | Gets or sets the default total action time (delay + movetime) for new mouse-related recording items. |
| | [MouseMoveTime](P_Ranorex_Core_Configuration_RecorderConfig_MouseMoveTime.md) | Gets or sets the default mouse move time for new mouse-related recording items. |
| | [ReplayGenerateReport](P_Ranorex_Core_Configuration_RecorderConfig_ReplayGenerateReport.md) | Gets or sets a value indicating whether a report should be generated when replaying. |
| | [ScreenshotPanelVisible](P_Ranorex_Core_Configuration_RecorderConfig_ScreenshotPanelVisible.md) | Gets or sets a value whether the screenshot (and properties) panel is visible when a recorder window is opened. |
| | [UseConfiguredTimingsOnRecord](P_Ranorex_Core_Configuration_RecorderConfig_UseConfiguredTimingsOnRecord.md) | Gets or sets a value indicating whether to use the configured timings or the actual time between actions when recording. |
| | [UseDefaultLogging](P_Ranorex_Core_Configuration_RecorderConfig_UseDefaultLogging.md) | Gets or sets a value indicating whether to use default messages for the recorder items that have a default logging message. |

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