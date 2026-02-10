# Configuration.ConfigurationParam Class

> **Summary:** Represents a single configuration parameter with a name, type and default and current value.


| | ConfigurationConfigurationParam Class |
|---|---|

 
> **Summary:** Represents a single configuration parameter with a name, type and default and current value.
 Inheritance Hierarchy System Object 
 Ranorex.Core Configuration ConfigurationParam 
 Ranorex.Core Configuration CustomConfigurationParam 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class ConfigurationParamPublic Class ConfigurationParam
```

 
The Configuration ConfigurationParam type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [Configuration ConfigurationParam(CaseInsensitiveString, Object, Boolean)](M_Ranorex_Core_Configuration_ConfigurationParam__ctor_1.md) | Initializes a new instance of the Configuration ConfigurationParam class. |
| | [Configuration ConfigurationParam(CaseInsensitiveString, Object, Configuration ConfigurationParam CheckValueHandler, Boolean)](M_Ranorex_Core_Configuration_ConfigurationParam__ctor.md) | Initializes a new instance of the Configuration ConfigurationParam class. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [DefaultValue](P_Ranorex_Core_Configuration_ConfigurationParam_DefaultValue.md) | Gets the parameter's default value. |
| | [Dirty](P_Ranorex_Core_Configuration_ConfigurationParam_Dirty.md) | Gets a value specifying if the [Value](P_Ranorex_Core_Configuration_ConfigurationParam_Value.md) has been changed since last loading/saving the parameter. |
| | [DirtyIfEqualValue](P_Ranorex_Core_Configuration_ConfigurationParam_DirtyIfEqualValue.md) | Gets or sets a value indicating whether the [Dirty](P_Ranorex_Core_Configuration_ConfigurationParam_Dirty.md) flag is set when setting the [Value](P_Ranorex_Core_Configuration_ConfigurationParam_Value.md) even if the old and the new values are equal. |
| | [Local](P_Ranorex_Core_Configuration_ConfigurationParam_Local.md) | Defines if the parameter should be exported or imported. |
| | [Name](P_Ranorex_Core_Configuration_ConfigurationParam_Name.md) | Gets the parameter name. |
| | [Type](P_Ranorex_Core_Configuration_ConfigurationParam_Type.md) | Gets the parameter's type. |
| | [Value](P_Ranorex_Core_Configuration_ConfigurationParam_Value.md) | Gets or sets the value. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Clone](M_Ranorex_Core_Configuration_ConfigurationParam_Clone.md) | Clones this instance. |
| | [Equals](M_Ranorex_Core_Configuration_ConfigurationParam_Equals.md) | Determines whether the specified object is equal to the current object. (Overrides [Object Equals(Object)](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](M_Ranorex_Core_Configuration_ConfigurationParam_GetHashCode.md) | Serves as the hash function (Overrides [Object GetHashCode ](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString](M_Ranorex_Core_Configuration_ConfigurationParam_ToString.md) | Returns a [String](https://docs.microsoft.com/dotnet/api/system.string) that represents the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Overrides [Object ToString ](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString).) |

 Top See Also 
#### Reference
 Ranorex.Core Namespace