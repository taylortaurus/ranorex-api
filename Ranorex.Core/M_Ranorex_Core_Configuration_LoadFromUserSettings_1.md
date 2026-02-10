# Configuration.LoadFromUserSettings Method (Configuration, Boolean)

> **Summary:** Creates a configuration instance from user settings (current user / application data).


| | ConfigurationLoadFromUserSettings Method (Configuration, Boolean) |
|---|---|

 
> **Summary:** Creates a configuration instance from user settings (current user / application data).
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Configuration LoadFromUserSettings(
	Configuration parent,
	bool createIfNotFound
)Public Shared Function LoadFromUserSettings ( 
	parent As Configuration,
	createIfNotFound As Boolean
) As Configuration
```

 
#### Parameters
 parent Type: Ranorex.Core Configuration 
 The parent configuration. createIfNotFound Type: System Boolean 
 If set to true and no configuration file is found in the user settings, then a configuration file is created. 
#### Return Value
 Type: Configuration 
 The loaded configuration instance. See Also 
#### Reference
 Configuration Class LoadFromUserSettings Overload Ranorex.Core Namespace