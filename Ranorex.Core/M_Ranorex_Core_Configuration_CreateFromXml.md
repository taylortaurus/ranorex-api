# Configuration.CreateFromXml Method

> **Summary:** Creates a configuration instance from an XML representation.


| | ConfigurationCreateFromXml Method |
|---|---|

 
> **Summary:** Creates a configuration instance from an XML representation.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Configuration CreateFromXml(
	XmlNode node,
	Configuration parent,
	bool mergeNonLocal,
	Configuration currentLocal
)Public Shared Function CreateFromXml ( 
	node As XmlNode,
	parent As Configuration,
	mergeNonLocal As Boolean,
	currentLocal As Configuration
) As Configuration
```

 
#### Parameters
 node Type: XmlNode 
 The node. parent Type: Ranorex.Core Configuration 
 The parent. mergeNonLocal Type: System Boolean 
 If true, the loaded non-local parameters are merged with the local parameters from the specified local config. currentLocal Type: Ranorex.Core Configuration 
 The current local config to merge with if only non-local parameters are loaded. 
#### Return Value
 Type: Configuration 
 The created configuration instance. See Also 
#### Reference
 Configuration Class Ranorex.Core Namespace