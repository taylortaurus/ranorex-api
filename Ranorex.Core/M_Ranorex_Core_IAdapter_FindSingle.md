# IAdapter.FindSingle Method (RxPath)

> **Summary:** Applies a Ranorex Path to the adapter, returning an Element.


| | IAdapterFindSingle Method (RxPath) |
|---|---|

 
> **Summary:** Applies a Ranorex Path to the adapter, returning an [Element](P_Ranorex_Core_IAdapter_Element.md).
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
| [ElementNotFoundException](../Ranorex/T_Ranorex_ElementNotFoundException.md) | If no element is found. |

 See Also 
#### Reference
 IAdapter Interface FindSingle Overload Ranorex.Core Namespace