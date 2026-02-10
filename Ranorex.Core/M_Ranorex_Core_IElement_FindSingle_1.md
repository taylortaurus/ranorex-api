# IElement.FindSingle Method (RxPath, Duration)

> **Summary:** Applies a Ranorex Path to the element.


| | IElementFindSingle Method (RxPath, Duration) |
|---|---|

 
> **Summary:** Applies a Ranorex Path to the element.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyElement FindSingle(
	RxPath path,
	Duration timeout
)Function FindSingle ( 
	path As RxPath,
	timeout As Duration
) As Element
```

 
#### Parameters
 path Type: Ranorex.Core RxPath 
 The RxPath to apply. timeout Type: Ranorex Duration 
 The time to keep looking for the element. 
#### Return Value
 Type: Element 
 The first element found. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If path is null . |
| [ElementNotFoundException](../Ranorex/T_Ranorex_ElementNotFoundException.md) | If no element is found within the timeout. |

 See Also 
#### Reference
 IElement Interface FindSingle Overload Ranorex.Core Namespace