# WinformsCoreControl Constructor (Element)

> **Summary:** Creates a new WinformsCoreControl adapter instance.


| | WinformsCoreControl Constructor (Element) |
|---|---|

 
> **Summary:** Creates a new [WinformsCoreControl](T_Ranorex_WinformsCoreControl.md) adapter instance.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.WinForms.Core (in Ranorex.Plugin.WinForms.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic WinformsCoreControl(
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
 WinformsCoreControl Class WinformsCoreControl Overload Ranorex Namespace