# Configuration.KeyboardConfig Class

> **Summary:** A collection of configuration parameters for the Keyboard class.


| | ConfigurationKeyboardConfig Class |
|---|---|

 
> **Summary:** A collection of configuration parameters for the [Keyboard](../Ranorex/T_Ranorex_Keyboard.md) class.
 Inheritance Hierarchy System Object 
 Ranorex.Core Configuration AbstractConfig 
 Ranorex.Core Configuration KeyboardConfig 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class KeyboardConfig : ConfigurationAbstractConfigPublic Class KeyboardConfig
	Inherits ConfigurationAbstractConfig
```

 
The Configuration KeyboardConfig type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [PressSequencePreDelay](P_Ranorex_Core_Configuration_KeyboardConfig_PressSequencePreDelay.md) | Gets or sets the time to wait before starting to press a key sequence in the [Press(String)](../Ranorex/M_Ranorex_Keyboard_Press_8.md) method. |
| | [SequenceFocusBackoffInterval](P_Ranorex_Core_Configuration_KeyboardConfig_SequenceFocusBackoffInterval.md) | Gets or sets the cumulative time interval (ms) between focus attempts. |
| | [SequenceFocusMaxRetries](P_Ranorex_Core_Configuration_KeyboardConfig_SequenceFocusMaxRetries.md) | Gets or sets the number of retries made when trying to focus the target element of a key sequence. |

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