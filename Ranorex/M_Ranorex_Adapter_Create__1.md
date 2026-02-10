# Adapter.Create(T) Method (Element)

> **Summary:** Constructs an adapter of a specific type for a given element.


| | AdapterCreateT Method (Element) |
|---|---|

 
> **Summary:** Constructs an adapter of a specific type for a given element.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static T Create<T>(
	Element element
)
where T : Adapter
Public Shared Function Create(Of T As Adapter) ( 
	element As Element
) As T
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element associated with the adapter. 
#### Type Parameters
 T The type of adapter to construct. The supplied type must inherit from Adapter , but most not be the Adapter type itself. 
#### Return Value
 Type: T 
 The adapter instance. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If element is null . |
| [CapabilityNotSupportedException](T_Ranorex_CapabilityNotSupportedException.md) | If the element does not support the capabilities required by this adapter. |
| [RanorexException](T_Ranorex_RanorexException.md) | If generating the adapter fails for another reason. |

 See Also 
#### Reference
 Adapter Class Create Overload Ranorex Namespace