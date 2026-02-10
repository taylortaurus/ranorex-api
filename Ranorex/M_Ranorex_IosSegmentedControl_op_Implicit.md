# IosSegmentedControl Implicit Conversion (Element to IosSegmentedControl)

> **Summary:** Implicitly converts an Element to an instance of this class.


| | IosSegmentedControl Conversion (Element to IosSegmentedControl) |
|---|---|

 
> **Summary:** Implicitly converts an [Element](../Ranorex.Core/T_Ranorex_Core_Element.md) to an instance of this class.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Mobile (in Ranorex.Plugin.Mobile.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static implicit operator IosSegmentedControl (
	Element element
)Public Shared Widening Operator CType ( 
	element As Element
) As IosSegmentedControl
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to convert. 
#### Return Value
 Type: IosSegmentedControl 
 The IosSegmentedControl. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If element is null . |
| [CapabilityNotSupportedException](T_Ranorex_CapabilityNotSupportedException.md) | If the element does not support the capabilities required by this adapter. |

 See Also 
#### Reference
 IosSegmentedControl Class Overload Ranorex Namespace