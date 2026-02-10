# TabPage.FromElement Method

> **Summary:** Converts an Element to an instance of this class.


| | TabPageFromElement Method |
|---|---|

 
> **Summary:** Converts an [Element](../Ranorex.Core/T_Ranorex_Core_Element.md) to an instance of this class.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static TabPage FromElement(
	Element element
)Public Shared Function FromElement ( 
	element As Element
) As TabPage
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to convert. 
#### Return Value
 Type: TabPage 
 The TabPage. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If element is null . |
| [CapabilityNotSupportedException](T_Ranorex_CapabilityNotSupportedException.md) | If the element does not support the capabilities required by this adapter. |

 See Also 
#### Reference
 TabPage Class Ranorex Namespace