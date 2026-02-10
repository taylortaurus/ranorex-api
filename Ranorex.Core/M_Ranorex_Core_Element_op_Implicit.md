# Element Implicit Conversion (String to Element)

> **Summary:** Implicitly converts a string to an element instance by searching the root.


| | Element Conversion (String to Element) |
|---|---|

 
> **Summary:** Implicitly converts a string to an element instance by searching the root.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static implicit operator Element (
	string path
)Public Shared Widening Operator CType ( 
	path As String
) As Element
```

 
#### Parameters
 path Type: System String 
 The search path. 
#### Return Value
 Type: Element 
 The result element. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If path is null . |
| [ElementNotFoundException](../Ranorex/T_Ranorex_ElementNotFoundException.md) | If no element is found. |
| [RxPathException](../Ranorex/T_Ranorex_RxPathException.md) | If the specified path is not valid. |

 Remarks The DefaultSearchTimeout is used to search for the specified path. See Also 
#### Reference
 Element Class Ranorex.Core Namespace