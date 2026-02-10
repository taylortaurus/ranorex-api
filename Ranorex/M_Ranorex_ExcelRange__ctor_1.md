# ExcelRange Constructor (Element)

> **Summary:** Creates a new ExcelRange adapter instance.


| | ExcelRange Constructor (Element) |
|---|---|

 
> **Summary:** Creates a new [ExcelRange](T_Ranorex_ExcelRange.md) adapter instance.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Office (in Ranorex.Plugin.Office.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic ExcelRange(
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
 ExcelRange Class ExcelRange Overload Ranorex Namespace