# WpfWin32Element Implicit Conversion (Element to WpfWin32Element)

> **Summary:** Implicitly converts an Element to an instance of this class.


| | WpfWin32Element Conversion (Element to WpfWin32Element) |
|---|---|

 
> **Summary:** Implicitly converts an [Element](../Ranorex.Core/T_Ranorex_Core_Element.md) to an instance of this class.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Wpf (in Ranorex.Plugin.Wpf.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static implicit operator WpfWin32Element (
	Element element
)Public Shared Widening Operator CType ( 
	element As Element
) As WpfWin32Element
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to convert. 
#### Return Value
 Type: WpfWin32Element 
 The WpfWin32Element. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If element is null . |
| [CapabilityNotSupportedException](T_Ranorex_CapabilityNotSupportedException.md) | If the element does not support the capabilities required by this adapter. |

 See Also 
#### Reference
 WpfWin32Element Class Overload Ranorex Namespace