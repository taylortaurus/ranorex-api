# ControlNet11 Constructor (Element)

> **Summary:** Creates a new ControlNet11 adapter instance.


| | ControlNet11 Constructor (Element) |
|---|---|

 
> **Summary:** Creates a new [ControlNet11](T_Ranorex_ControlNet11.md) adapter instance.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.WinForms (in Ranorex.Plugin.WinForms.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic ControlNet11(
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
 ControlNet11 Class ControlNet11 Overload Ranorex Namespace