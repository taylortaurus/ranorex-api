# AttributeDescriptor.ResolveWeight Method

> **Summary:** Resolves the weight.


| | AttributeDescriptorResolveWeight Method |
|---|---|

 
> **Summary:** Resolves the weight.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic int ResolveWeight(
	Element elem
)Public Function ResolveWeight ( 
	elem As Element
) As Integer
```

 
#### Parameters
 elem Type: Ranorex.Core Element 
 The element to resolve the weight for. Can be null. 
#### Return Value
 Type: Int32 
 The dynamic weight of the attribute. Remarks A weight smaller than 100 is not used in RanorexPath and should be used for transient values. See Also 
#### Reference
 AttributeDescriptor Class Ranorex.Core Namespace