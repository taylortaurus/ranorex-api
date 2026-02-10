# FlexDataItem Implicit Conversion (Element to FlexDataItem)

> **Summary:** Implicitly converts an Element to an instance of this class.


| | FlexDataItem Conversion (Element to FlexDataItem) |
|---|---|

 
> **Summary:** Implicitly converts an [Element](../Ranorex.Core/T_Ranorex_Core_Element.md) to an instance of this class.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Flex (in Ranorex.Plugin.Flex.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static implicit operator FlexDataItem (
	Element element
)Public Shared Widening Operator CType ( 
	element As Element
) As FlexDataItem
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to convert. 
#### Return Value
 Type: FlexDataItem 
 The FlexDataItem. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If element is null . |
| [CapabilityNotSupportedException](T_Ranorex_CapabilityNotSupportedException.md) | If the element does not support the capabilities required by this adapter. |

 See Also 
#### Reference
 FlexDataItem Class Overload Ranorex Namespace