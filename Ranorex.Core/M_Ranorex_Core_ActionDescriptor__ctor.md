# ActionDescriptor Constructor

> **Summary:** Creates a new action descriptor.


| | ActionDescriptor Constructor |
|---|---|

 
> **Summary:** Creates a new action descriptor.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic ActionDescriptor(
	string name,
	string description,
	ActionDescriptorArgument returns,
	IList<ActionDescriptorArgument> arguments
)Public Sub New ( 
	name As String,
	description As String,
	returns As ActionDescriptorArgument,
	arguments As IList(Of ActionDescriptorArgument)
)
```

 
#### Parameters
 name Type: System String 
 The name of the action. Should be CamelCased. description Type: System String 
 A short description of the action, its parameters and what is supposed to do. returns Type: Ranorex.Core ActionDescriptor Argument 
 The return value of the action. If nothing is returned, pass null here. arguments Type: System.Collections.Generic IList ActionDescriptor Argument 
 A list of key-value pairs describing the arguments for the action. See Also 
#### Reference
 ActionDescriptor Class Ranorex.Core Namespace