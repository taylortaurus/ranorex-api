# Capability Constructor (String, String, String, Image, Boolean, IList(ActionDescriptor), IList(AttributeDescriptor), String, String)

> **Summary:** Creates a new capability.


| | Capability Constructor (String, String, String, Image, Boolean, IListActionDescriptor, IListAttributeDescriptor, String, String) |
|---|---|

 
> **Summary:** Creates a new capability.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Capability(
	string displayName,
	string shortName,
	string description,
	Image icon,
	bool isUsefulContainer,
	IList<ActionDescriptor> actions,
	IList<AttributeDescriptor> attributes,
	string labelAttributeName,
	string contentAttributeName
)Public Sub New ( 
	displayName As String,
	shortName As String,
	description As String,
	icon As Image,
	isUsefulContainer As Boolean,
	actions As IList(Of ActionDescriptor),
	attributes As IList(Of AttributeDescriptor),
	labelAttributeName As String,
	contentAttributeName As String
)
```

 
#### Parameters
 displayName Type: System String 
 The name of the capability. This should be CamelCased. shortName Type: System String 
 The shorthand name of the capability. This is not required to be unique. description Type: System String 
 A short description of the capability. icon Type: System.Drawing Image 
 An icon which represents the capability, or null to use the default icon. isUsefulContainer Type: System Boolean 
 If true, the capability represents, from a user interface perspective, a useful/logical container. and is used alternatively to the name in RxPath. actions Type: System.Collections.Generic IList ActionDescriptor 
 A list of actions provided by this capability. attributes Type: System.Collections.Generic IList AttributeDescriptor 
 A list of attributes provided by this capability. labelAttributeName Type: System String 
 Name of the attribute which acts as a label (can be null). contentAttributeName Type: System String 
 Name of the attribute which represents the content of an element (can be null). See Also 
#### Reference
 Capability Class Capability Overload Ranorex.Core Namespace