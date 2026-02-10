# Adapter.FindSingle Method (RxPath)

> **Summary:** Applies a Ranorex Path to the adapter, returning an Element.


| | AdapterFindSingle Method (RxPath) |
|---|---|

 
> **Summary:** Applies a Ranorex Path to the adapter, returning an [Element](P_Ranorex_Adapter_Element.md).
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Element FindSingle(
	RxPath path
)Public Function FindSingle ( 
	path As RxPath
) As Element
```

 
#### Parameters
 path Type: Ranorex.Core RxPath 
 The RxPath to apply. 
#### Return Value
 Type: Element 
 The first element found. 
#### Implements
 IAdapter FindSingle(RxPath) 
 Exceptions 
| Exception | Condition |
|---|---|
| [ElementNotFoundException](T_Ranorex_ElementNotFoundException.md) | If no element is found. |

 See Also 
#### Reference
 Adapter Class FindSingle Overload Ranorex Namespace