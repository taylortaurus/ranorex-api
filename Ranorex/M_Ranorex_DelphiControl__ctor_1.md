# DelphiControl Constructor (Element)

> **Summary:** Creates a new DelphiControl adapter instance.


| | DelphiControl Constructor (Element) |
|---|---|

 
> **Summary:** Creates a new [DelphiControl](T_Ranorex_DelphiControl.md) adapter instance.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Win32 (in Ranorex.Plugin.Win32.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic DelphiControl(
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
 DelphiControl Class DelphiControl Overload Ranorex Namespace