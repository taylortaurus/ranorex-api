# UIAutomationValue Implicit Conversion (Element to UIAutomationValue)

> **Summary:** Implicitly converts an Element to an instance of this class.


| | UIAutomationValue Conversion (Element to UIAutomationValue) |
|---|---|

 
> **Summary:** Implicitly converts an [Element](../Ranorex.Core/T_Ranorex_Core_Element.md) to an instance of this class.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Uia (in Ranorex.Plugin.Uia.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static implicit operator UIAutomationValue (
	Element element
)Public Shared Widening Operator CType ( 
	element As Element
) As UIAutomationValue
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to convert. 
#### Return Value
 Type: UIAutomationValue 
 The UIAutomationValue. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If element is null . |
| [CapabilityNotSupportedException](T_Ranorex_CapabilityNotSupportedException.md) | If the element does not support the capabilities required by this adapter. |

 See Also 
#### Reference
 UIAutomationValue Class Overload Ranorex Namespace