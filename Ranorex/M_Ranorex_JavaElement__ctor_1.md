# JavaElement Constructor (Element)

> **Summary:** Creates a new JavaElement adapter instance.


| | JavaElement Constructor (Element) |
|---|---|

 
> **Summary:** Creates a new [JavaElement](T_Ranorex_JavaElement.md) adapter instance.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Java (in Ranorex.Plugin.Java.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic JavaElement(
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
 JavaElement Class JavaElement Overload Ranorex Namespace