# Adapter.Create Method (Type, Element)

> **Summary:** Constructs an adapter of a specific type for a given element.


| | AdapterCreate Method (Type, Element) |
|---|---|

 
> **Summary:** Constructs an adapter of a specific type for a given element.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static Adapter Create(
	Type adapterType,
	Element element
)Public Shared Function Create ( 
	adapterType As Type,
	element As Element
) As Adapter
```

 
#### Parameters
 adapterType Type: System Type 
 The type of adapter to construct. The supplied type must inherit from Adapter , but must not be the Adapter type itself. element Type: Ranorex.Core Element 
 The element associated with the adapter. 
#### Return Value
 Type: Adapter 
 The adapter instance. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If element is null . |
| [CapabilityNotSupportedException](T_Ranorex_CapabilityNotSupportedException.md) | If the element does not support the capabilities required by this adapter. |
| [RanorexCoreException](../Ranorex.Core/T_Ranorex_Core_RanorexCoreException.md) | Thrown if the adapterType does not inherit from [Adapter](T_Ranorex_Adapter.md). |
| [RanorexException](T_Ranorex_RanorexException.md) | If generating the adapter fails for another reason. |

 See Also 
#### Reference
 Adapter Class Create Overload Ranorex Namespace