# WpfWin32Element Constructor (Element)

> **Summary:** Creates a new WpfWin32Element adapter instance.


| | WpfWin32Element Constructor (Element) |
|---|---|

 
> **Summary:** Creates a new [WpfWin32Element](T_Ranorex_WpfWin32Element.md) adapter instance.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Wpf (in Ranorex.Plugin.Wpf.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic WpfWin32Element(
	Element element
)Public Sub New ( 
	element As Element
)
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to create the adapter for. Exceptions 
| Exception | Condition |
|---|---|
| [NullReferenceException](https://docs.microsoft.com/dotnet/api/system.nullreferenceexception) | If element is null . |
| [CapabilityNotSupportedException](T_Ranorex_CapabilityNotSupportedException.md) | If the element does not support the capabilities required by this adapter. |

 See Also 
#### Reference
 WpfWin32Element Class WpfWin32Element Overload Ranorex Namespace