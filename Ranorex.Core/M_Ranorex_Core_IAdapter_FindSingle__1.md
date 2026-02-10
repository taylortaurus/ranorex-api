# IAdapter.FindSingle(T) Method (RxPath)

> **Summary:** Applies a Ranorex Path to the adapter, returning a specific adapter type (e.g. Role or Capability).


| | IAdapterFindSingleT Method (RxPath) |
|---|---|

 
> **Summary:** Applies a Ranorex Path to the adapter, returning a specific adapter type (e.g. Role or Capability).
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyT FindSingle<T>(
	RxPath path
)
where T : Adapter
Function FindSingle(Of T As Adapter) ( 
	path As RxPath
) As T
```

 
#### Parameters
 path Type: Ranorex.Core RxPath 
 The RxPath to apply. 
#### Type Parameters
 T The expected adapter type. The supplied type must inherit from Adapter , but most not be the Adapter type itself. 
#### Return Value
 Type: T 
 The first element found converted to the specified adapter type. Exceptions 
| Exception | Condition |
|---|---|
| [ElementNotFoundException](../Ranorex/T_Ranorex_ElementNotFoundException.md) | If no element is found. |
| [CapabilityNotSupportedException](../Ranorex/T_Ranorex_CapabilityNotSupportedException.md) | If the element does not support the capabilities required by this adapter. |

 See Also 
#### Reference
 IAdapter Interface FindSingle Overload Ranorex.Core Namespace