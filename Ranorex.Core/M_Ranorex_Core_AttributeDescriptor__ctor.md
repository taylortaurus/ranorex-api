# AttributeDescriptor Constructor (String, String, Type, Int32)

> **Summary:** Creates a new (read-only) element attribute descriptor.


| | AttributeDescriptor Constructor (String, String, Type, Int32) |
|---|---|

 
> **Summary:** Creates a new (read-only) element attribute descriptor.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic AttributeDescriptor(
	string name,
	string description,
	Type valueType,
	int weight
)Public Sub New ( 
	name As String,
	description As String,
	valueType As Type,
	weight As Integer
)
```

 
#### Parameters
 name Type: System String 
 The name of the attribute. This should be CamelCased. description Type: System String 
 A short description of the attribute. valueType Type: System Type 
 The type of the attribute. This type should provide a useful ToString() implementation. weight Type: System Int32 
 The weight of this attribute in the context of the element. If the weight is <100 it is not used in the RanorexPath. Remarks The created attribute descriptor is read-only and its TruncationLength is set to Int32.MaxValue . See Also 
#### Reference
 AttributeDescriptor Class AttributeDescriptor Overload Ranorex.Core Namespace