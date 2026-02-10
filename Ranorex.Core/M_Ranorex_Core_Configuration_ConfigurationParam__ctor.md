# Configuration.ConfigurationParam Constructor (CaseInsensitiveString, Object, Configuration.ConfigurationParam.CheckValueHandler, Boolean)

> **Summary:** Initializes a new instance of the ConfigurationConfigurationParam class.


| | ConfigurationConfigurationParam Constructor (CaseInsensitiveString, Object, ConfigurationConfigurationParamCheckValueHandler, Boolean) |
|---|---|

 
> **Summary:** Initializes a new instance of the [Configuration ConfigurationParam](T_Ranorex_Core_Configuration_ConfigurationParam.md) class.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic ConfigurationParam(
	CaseInsensitiveString name,
	Object defaultValue,
	ConfigurationConfigurationParamCheckValueHandler checkValueHandler,
	bool local
)Public Sub New ( 
	name As CaseInsensitiveString,
	defaultValue As Object,
	checkValueHandler As ConfigurationConfigurationParamCheckValueHandler,
	local As Boolean
)
```

 
#### Parameters
 name Type: CaseInsensitiveString 
 The name of the parameter. Must not contain spaces or other characters that are not allowed in XML tags. defaultValue Type: System Object 
 The default value of the parameter. checkValueHandler Type: Ranorex.Core Configuration ConfigurationParam CheckValueHandler 
 A delegate that checks whether a value is valid for this parameter. local Type: System Boolean 
 Defines if the parameter should be exported or not. False means it will be in the solution settings. See Also 
#### Reference
 Configuration ConfigurationParam Class Configuration ConfigurationParam Overload Ranorex.Core Namespace