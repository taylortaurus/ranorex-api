# WpfCoreElement Constructor (Element)

> **Summary:** Creates a new WpfCoreElement adapter instance.


| | WpfCoreElement Constructor (Element) |
|---|---|

 
> **Summary:** Creates a new [WpfCoreElement](T_Ranorex_WpfCoreElement.md) adapter instance.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Wpf.Core (in Ranorex.Plugin.Wpf.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic WpfCoreElement(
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
 WpfCoreElement Class WpfCoreElement Overload Ranorex Namespace