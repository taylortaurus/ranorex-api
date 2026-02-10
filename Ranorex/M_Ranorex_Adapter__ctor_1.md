# Adapter Constructor (Element)

> **Summary:** Checks if the element provides the required capabilities for this adapter.


| | Adapter Constructor (Element) |
|---|---|

 
> **Summary:** Checks if the element provides the required capabilities for this adapter.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyprotected Adapter(
	Element element
)Protected Sub New ( 
	element As Element
)
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to construct an adapter for. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If element is null . |
| [CapabilityNotSupportedException](T_Ranorex_CapabilityNotSupportedException.md) | If the element does not support the capabilities required by this adapter. |

 See Also 
#### Reference
 Adapter Class Adapter Overload Ranorex Namespace