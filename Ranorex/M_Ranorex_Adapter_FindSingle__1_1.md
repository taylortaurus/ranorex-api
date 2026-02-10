# Adapter.FindSingle(T) Method (RxPath, Duration)

> **Summary:** Applies a Ranorex Path to the adapter, returning a specific adapter type (e.g. Role or Capability).


| | AdapterFindSingleT Method (RxPath, Duration) |
|---|---|

 
> **Summary:** Applies a Ranorex Path to the adapter, returning a specific adapter type (e.g. Role or Capability).
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic T FindSingle<T>(
	RxPath path,
	Duration timeout
)
where T : Adapter
Public Function FindSingle(Of T As Adapter) ( 
	path As RxPath,
	timeout As Duration
) As T
```

 
#### Parameters
 path Type: Ranorex.Core RxPath 
 The RxPath to apply. timeout Type: Ranorex Duration 
 The time to keep looking for the element. 
#### Type Parameters
 T The expected adapter type. The supplied type must inherit from Adapter , but most not be the Adapter type itself. 
#### Return Value
 Type: T 
 The first element found converted to the specified adapter type. 
#### Implements
 IAdapter FindSingle T (RxPath, Duration) 
 Exceptions 
| Exception | Condition |
|---|---|
| [ElementNotFoundException](T_Ranorex_ElementNotFoundException.md) | If no element is found within the timeout. |
| [CapabilityNotSupportedException](T_Ranorex_CapabilityNotSupportedException.md) | If the element does not support the capabilities required by this adapter. |

 See Also 
#### Reference
 Adapter Class FindSingle Overload Ranorex Namespace