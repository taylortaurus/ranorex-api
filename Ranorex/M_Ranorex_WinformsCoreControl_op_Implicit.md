# WinformsCoreControl Implicit Conversion (Element to WinformsCoreControl)

> **Summary:** Implicitly converts an Element to an instance of this class.


| | WinformsCoreControl Conversion (Element to WinformsCoreControl) |
|---|---|

 
> **Summary:** Implicitly converts an [Element](../Ranorex.Core/T_Ranorex_Core_Element.md) to an instance of this class.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.WinForms.Core (in Ranorex.Plugin.WinForms.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static implicit operator WinformsCoreControl (
	Element element
)Public Shared Widening Operator CType ( 
	element As Element
) As WinformsCoreControl
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to convert. 
#### Return Value
 Type: WinformsCoreControl 
 The WinformsCoreControl. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If element is null . |
| [CapabilityNotSupportedException](T_Ranorex_CapabilityNotSupportedException.md) | If the element does not support the capabilities required by this adapter. |

 See Also 
#### Reference
 WinformsCoreControl Class Overload Ranorex Namespace