# TreeItem Constructor (Element)

> **Summary:** Creates a new TreeItem adapter instance.


| | TreeItem Constructor (Element) |
|---|---|

 
> **Summary:** Creates a new [TreeItem](T_Ranorex_TreeItem.md) adapter instance.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic TreeItem(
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
 TreeItem Class TreeItem Overload Ranorex Namespace