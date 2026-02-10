# Configuration.CreateFromFile Method

> **Summary:** Creates a configuration instance from an XML file.


| | ConfigurationCreateFromFile Method |
|---|---|

 
> **Summary:** Creates a configuration instance from an XML file.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Configuration CreateFromFile(
	string settingsFile,
	Configuration parent,
	bool importMode
)Public Shared Function CreateFromFile ( 
	settingsFile As String,
	parent As Configuration,
	importMode As Boolean
) As Configuration
```

 
#### Parameters
 settingsFile Type: System String 
 The name of the file. parent Type: Ranorex.Core Configuration 
 The designated parent configuration. importMode Type: System Boolean 
 If set to true, merge imported nonlocal parameters with current local parameters. 
#### Return Value
 Type: Configuration 
 The loaded configuration instance. See Also 
#### Reference
 Configuration Class Ranorex.Core Namespace