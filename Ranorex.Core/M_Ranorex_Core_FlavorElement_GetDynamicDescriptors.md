# FlavorElement.GetDynamicDescriptors Method

> **Summary:** Gets the descriptors for the dynamic attributes and actions that the element supports.


| | FlavorElementGetDynamicDescriptors Method |
|---|---|

 
> **Summary:** Gets the descriptors for the dynamic attributes and actions that the element supports.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual void GetDynamicDescriptors(
	out IList<AttributeDescriptor> attributes,
	out IList<ActionDescriptor> actions
)Public Overridable Sub GetDynamicDescriptors ( 
	<OutAttribute> ByRef attributes As IList(Of AttributeDescriptor),
	<OutAttribute> ByRef actions As IList(Of ActionDescriptor)
)
```

 
#### Parameters
 attributes Type: System.Collections.Generic IList AttributeDescriptor 
 The dynamic attributes that the element supports. actions Type: System.Collections.Generic IList ActionDescriptor 
 The dynamic actions that the element supports. Remarks The default implementation returns empty lists for attributes and actions . Any overriding method should fill the returned lists. See Also 
#### Reference
 FlavorElement Class Ranorex.Core Namespace