# Configuration.ToXmlNode Method

> **Summary:** Creates a XML node representing the parameters in the configuration instance.


| | ConfigurationToXmlNode Method |
|---|---|

 
> **Summary:** Creates a XML node representing the parameters in the configuration instance.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic XmlNode ToXmlNode(
	XmlNode parent,
	bool forExport
)Public Function ToXmlNode ( 
	parent As XmlNode,
	forExport As Boolean
) As XmlNode
```

 
#### Parameters
 parent Type: XmlNode 
 The desired parent XML node. forExport Type: System Boolean 
 If set to true, only non-local parameters are stored. 
#### Return Value
 Type: XmlNode 
 The created XML node. See Also 
#### Reference
 Configuration Class Ranorex.Core Namespace