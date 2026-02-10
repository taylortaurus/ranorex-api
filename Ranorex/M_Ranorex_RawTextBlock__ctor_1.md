# RawTextBlock Constructor (Element)

> **Summary:** Creates a new RawTextBlock adapter instance.


| | RawTextBlock Constructor (Element) |
|---|---|

 
> **Summary:** Creates a new [RawTextBlock](T_Ranorex_RawTextBlock.md) adapter instance.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.RawText (in Ranorex.Plugin.RawText.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic RawTextBlock(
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
 RawTextBlock Class RawTextBlock Overload Ranorex Namespace