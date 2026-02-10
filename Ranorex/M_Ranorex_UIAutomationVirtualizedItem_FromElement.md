# UIAutomationVirtualizedItem.FromElement Method

> **Summary:** Converts an Element to an instance of this class.


| | UIAutomationVirtualizedItemFromElement Method |
|---|---|

 
> **Summary:** Converts an [Element](../Ranorex.Core/T_Ranorex_Core_Element.md) to an instance of this class.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Uia (in Ranorex.Plugin.Uia.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static UIAutomationVirtualizedItem FromElement(
	Element element
)Public Shared Function FromElement ( 
	element As Element
) As UIAutomationVirtualizedItem
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to convert. 
#### Return Value
 Type: UIAutomationVirtualizedItem 
 The UIAutomationVirtualizedItem. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If element is null . |
| [CapabilityNotSupportedException](T_Ranorex_CapabilityNotSupportedException.md) | If the element does not support the capabilities required by this adapter. |

 See Also 
#### Reference
 UIAutomationVirtualizedItem Class Ranorex Namespace