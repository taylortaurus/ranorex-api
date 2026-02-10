# Adapter.TryFindSingle(T) Method (RxPath, Duration, T)

> **Summary:** Tries to apply a Ranorex Path to the adapter, returning a specific adapter type (e.g. Role or Capability).


| | AdapterTryFindSingleT Method (RxPath, Duration, T) |
|---|---|

 
> **Summary:** Tries to apply a Ranorex Path to the adapter, returning a specific adapter type (e.g. Role or Capability).
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic bool TryFindSingle<T>(
	RxPath path,
	Duration timeout,
	out T foundAdapter
)
where T : Adapter
Public Function TryFindSingle(Of T As Adapter) ( 
	path As RxPath,
	timeout As Duration,
	<OutAttribute> ByRef foundAdapter As T
) As Boolean
```

 
#### Parameters
 path Type: Ranorex.Core RxPath 
 The RxPath to apply. timeout Type: Ranorex Duration 
 The time to keep looking for the element. foundAdapter Type: T 
 The first element found converted to the specified adapter type or null if no element is found within the timeout or the element does not support the capabilities to create the specified adapter type. 
#### Type Parameters
 T The expected adapter type. The supplied type must inherit from Adapter , but most not be the Adapter type itself. 
#### Return Value
 Type: Boolean 
 True if an element is found for the specified path within the specified timeout and the specified adapter type could be created, otherwise false . 
#### Implements
 IAdapter TryFindSingle T (RxPath, Duration, T ) 
 See Also 
#### Reference
 Adapter Class TryFindSingle Overload Ranorex Namespace