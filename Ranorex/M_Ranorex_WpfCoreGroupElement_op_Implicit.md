# WpfCoreGroupElement Implicit Conversion (Element to WpfCoreGroupElement)

> **Summary:** Implicitly converts an Element to an instance of this class.


| | WpfCoreGroupElement Conversion (Element to WpfCoreGroupElement) |
|---|---|

 
> **Summary:** Implicitly converts an [Element](../Ranorex.Core/T_Ranorex_Core_Element.md) to an instance of this class.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Wpf.Core (in Ranorex.Plugin.Wpf.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static implicit operator WpfCoreGroupElement (
	Element element
)Public Shared Widening Operator CType ( 
	element As Element
) As WpfCoreGroupElement
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to convert. 
#### Return Value
 Type: WpfCoreGroupElement 
 The WpfGroupElement. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If element is null . |
| [CapabilityNotSupportedException](T_Ranorex_CapabilityNotSupportedException.md) | If the element does not support the capabilities required by this adapter. |

 See Also 
#### Reference
 WpfCoreGroupElement Class Overload Ranorex Namespace