# IElement.FindSingle Method (RxPath)

> **Summary:** Applies a Ranorex Path to the element.


| | IElementFindSingle Method (RxPath) |
|---|---|

 
> **Summary:** Applies a Ranorex Path to the element.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyElement FindSingle(
	RxPath path
)Function FindSingle ( 
	path As RxPath
) As Element
```

 
#### Parameters
 path Type: Ranorex.Core RxPath 
 The RxPath to apply. 
#### Return Value
 Type: Element 
 The first element found. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If path is null . |
| [ElementNotFoundException](../Ranorex/T_Ranorex_ElementNotFoundException.md) | If no element is found. |

 See Also 
#### Reference
 IElement Interface FindSingle Overload Ranorex.Core Namespace