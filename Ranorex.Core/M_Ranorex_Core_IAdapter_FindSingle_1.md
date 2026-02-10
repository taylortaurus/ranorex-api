# IAdapter.FindSingle Method (RxPath, Duration)

> **Summary:** Applies a Ranorex Path to the adapter, returning an Element.


| | IAdapterFindSingle Method (RxPath, Duration) |
|---|---|

 
> **Summary:** Applies a Ranorex Path to the adapter, returning an [Element](P_Ranorex_Core_IAdapter_Element.md).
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
| [ElementNotFoundException](../Ranorex/T_Ranorex_ElementNotFoundException.md) | If no element is found within the timeout. |

 See Also 
#### Reference
 IAdapter Interface FindSingle Overload Ranorex.Core Namespace