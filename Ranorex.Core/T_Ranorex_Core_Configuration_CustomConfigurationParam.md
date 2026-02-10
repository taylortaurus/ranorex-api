# Configuration.CustomConfigurationParam Class

> **Summary:** Represents a custom configuration parameter that can be registered at runtime (see Register(ConfigurationCustomConfigurationParam) method).


| | ConfigurationCustomConfigurationParam Class |
|---|---|

 
> **Summary:** Represents a custom configuration parameter that can be registered at runtime (see [Register(Configuration CustomConfigurationParam)](M_Ranorex_Core_Configuration_Register.md) method).
 Inheritance Hierarchy System Object 
 Ranorex.Core Configuration ConfigurationParam 
 Ranorex.Core Configuration CustomConfigurationParam 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class CustomConfigurationParam : ConfigurationConfigurationParamPublic Class CustomConfigurationParam
	Inherits ConfigurationConfigurationParam
```

 
The Configuration CustomConfigurationParam type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [Configuration CustomConfigurationParam(CaseInsensitiveString, String, String, String, Object)](M_Ranorex_Core_Configuration_CustomConfigurationParam__ctor.md) | Initializes a new instance of the Configuration CustomConfigurationParam class. |
| | [Configuration CustomConfigurationParam(CaseInsensitiveString, String, String, String, Object, Configuration ConfigurationParam CheckValueHandler)](M_Ranorex_Core_Configuration_CustomConfigurationParam__ctor_1.md) | Initializes a new instance of the Configuration CustomConfigurationParam class. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [Category](P_Ranorex_Core_Configuration_CustomConfigurationParam_Category.md) | Gets the category for this parameter. |
| | [DefaultValue](P_Ranorex_Core_Configuration_ConfigurationParam_DefaultValue.md) | Gets the parameter's default value. (Inherited from [Configuration ConfigurationParam](T_Ranorex_Core_Configuration_ConfigurationParam.md).) |
| | [Description](P_Ranorex_Core_Configuration_CustomConfigurationParam_Description.md) | Gets the description of this parameter. |
| | [Dirty](P_Ranorex_Core_Configuration_ConfigurationParam_Dirty.md) | Gets a value specifying if the [Value](P_Ranorex_Core_Configuration_ConfigurationParam_Value.md) has been changed since last loading/saving the parameter. (Inherited from [Configuration ConfigurationParam](T_Ranorex_Core_Configuration_ConfigurationParam.md).) |
| | [DirtyIfEqualValue](P_Ranorex_Core_Configuration_ConfigurationParam_DirtyIfEqualValue.md) | Gets or sets a value indicating whether the [Dirty](P_Ranorex_Core_Configuration_ConfigurationParam_Dirty.md) flag is set when setting the [Value](P_Ranorex_Core_Configuration_ConfigurationParam_Value.md) even if the old and the new values are equal. (Inherited from [Configuration ConfigurationParam](T_Ranorex_Core_Configuration_ConfigurationParam.md).) |
| | [DisplayName](P_Ranorex_Core_Configuration_CustomConfigurationParam_DisplayName.md) | Gets the display name of this parameter. |
| | [Local](P_Ranorex_Core_Configuration_ConfigurationParam_Local.md) | Defines if the parameter should be exported or imported. (Inherited from [Configuration ConfigurationParam](T_Ranorex_Core_Configuration_ConfigurationParam.md).) |
| | [Name](P_Ranorex_Core_Configuration_ConfigurationParam_Name.md) | Gets the parameter name. (Inherited from [Configuration ConfigurationParam](T_Ranorex_Core_Configuration_ConfigurationParam.md).) |
| | [Type](P_Ranorex_Core_Configuration_ConfigurationParam_Type.md) | Gets the parameter's type. (Inherited from [Configuration ConfigurationParam](T_Ranorex_Core_Configuration_ConfigurationParam.md).) |
| | [Value](P_Ranorex_Core_Configuration_ConfigurationParam_Value.md) | Gets or sets the value. (Inherited from [Configuration ConfigurationParam](T_Ranorex_Core_Configuration_ConfigurationParam.md).) |
| | [Visible](P_Ranorex_Core_Configuration_CustomConfigurationParam_Visible.md) | Defines if the parameter is displayed on the user interface or not. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Clone](M_Ranorex_Core_Configuration_CustomConfigurationParam_Clone.md) | Clones this instance. (Overrides [Configuration ConfigurationParam Clone ](M_Ranorex_Core_Configuration_ConfigurationParam_Clone.md).) |
| | [Equals](M_Ranorex_Core_Configuration_ConfigurationParam_Equals.md) | Determines whether the specified object is equal to the current object. (Inherited from [Configuration ConfigurationParam](T_Ranorex_Core_Configuration_ConfigurationParam.md).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](M_Ranorex_Core_Configuration_ConfigurationParam_GetHashCode.md) | Serves as the hash function (Inherited from [Configuration ConfigurationParam](T_Ranorex_Core_Configuration_ConfigurationParam.md).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString](M_Ranorex_Core_Configuration_ConfigurationParam_ToString.md) | Returns a [String](https://docs.microsoft.com/dotnet/api/system.string) that represents the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Configuration ConfigurationParam](T_Ranorex_Core_Configuration_ConfigurationParam.md).) |

 Top See Also 
#### Reference
 Ranorex.Core Namespace