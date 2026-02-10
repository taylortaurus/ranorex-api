# TitleBar Implicit Conversion (Element to TitleBar)

> **Summary:** Implicitly converts an Element to an instance of this class.


| | TitleBar Conversion (Element to TitleBar) |
|---|---|

 
> **Summary:** Implicitly converts an [Element](../Ranorex.Core/T_Ranorex_Core_Element.md) to an instance of this class.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static implicit operator TitleBar (
	Element element
)Public Shared Widening Operator CType ( 
	element As Element
) As TitleBar
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to convert. 
#### Return Value
 Type: TitleBar 
 The TitleBar. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If element is null . |
| [CapabilityNotSupportedException](T_Ranorex_CapabilityNotSupportedException.md) | If the element does not support the capabilities required by this adapter. |

 See Also 
#### Reference
 TitleBar Class Overload Ranorex Namespace