# ExcelWorkBook Implicit Conversion (Element to ExcelWorkBook)

> **Summary:** Implicitly converts an Element to an instance of this class.


| | ExcelWorkBook Conversion (Element to ExcelWorkBook) |
|---|---|

 
> **Summary:** Implicitly converts an [Element](../Ranorex.Core/T_Ranorex_Core_Element.md) to an instance of this class.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Office (in Ranorex.Plugin.Office.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static implicit operator ExcelWorkBook (
	Element element
)Public Shared Widening Operator CType ( 
	element As Element
) As ExcelWorkBook
```

 
#### Parameters
 element Type: Ranorex.Core Element 
 The element to convert. 
#### Return Value
 Type: ExcelWorkBook 
 The ExcelWorkBook. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If element is null . |
| [CapabilityNotSupportedException](T_Ranorex_CapabilityNotSupportedException.md) | If the element does not support the capabilities required by this adapter. |

 See Also 
#### Reference
 ExcelWorkBook Class Overload Ranorex Namespace