# Configuration.CustomConfigurationParam Constructor (CaseInsensitiveString, String, String, String, Object, Configuration.ConfigurationParam.CheckValueHandler)

> **Summary:** Initializes a new instance of the ConfigurationCustomConfigurationParam class.


| | ConfigurationCustomConfigurationParam Constructor (CaseInsensitiveString, String, String, String, Object, ConfigurationConfigurationParamCheckValueHandler) |
|---|---|

 
> **Summary:** Initializes a new instance of the [Configuration CustomConfigurationParam](T_Ranorex_Core_Configuration_CustomConfigurationParam.md) class.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic CustomConfigurationParam(
	CaseInsensitiveString name,
	string displayName,
	string category,
	string description,
	Object defaultValue,
	ConfigurationConfigurationParamCheckValueHandler checkValueHandler
)Public Sub New ( 
	name As CaseInsensitiveString,
	displayName As String,
	category As String,
	description As String,
	defaultValue As Object,
	checkValueHandler As ConfigurationConfigurationParamCheckValueHandler
)
```

 
#### Parameters
 name Type: CaseInsensitiveString 
 The name of the parameter. Must not contain spaces or other characters that are not allowed in XML tags. displayName Type: System String 
 The display name of the parameter. category Type: System String 
 The category for the parameter. description Type: System String 
 The description of the parameter. defaultValue Type: System Object 
 The default value of the parameter. checkValueHandler Type: Ranorex.Core Configuration ConfigurationParam CheckValueHandler 
 A delegate that checks whether a value is valid for this parameter. See Also 
#### Reference
 Configuration CustomConfigurationParam Class Configuration CustomConfigurationParam Overload Ranorex.Core Namespace