# Adapter.Find(T) Method (RxPath, Duration)

> **Summary:** Applies a Ranorex Path to the adapter, returning instances of a specific adapter type (e.g. Role or Capability).


| | AdapterFindT Method (RxPath, Duration) |
|---|---|

 
> **Summary:** Applies a Ranorex Path to the adapter, returning instances of a specific adapter type (e.g. Role or Capability).
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic IList<T> Find<T>(
	RxPath path,
	Duration timeout
)
where T : Adapter
Public Function Find(Of T As Adapter) ( 
	path As RxPath,
	timeout As Duration
) As IList(Of T)
```

 
#### Parameters
 path Type: Ranorex.Core RxPath 
 The RxPath to apply. timeout Type: Ranorex Duration 
 The time to keep looking for at least one element matching the path. 
#### Type Parameters
 T The expected adapter type. The supplied type must inherit from Adapter , but most not be the Adapter type itself. 
#### Return Value
 Type: IList T 
 The result list of the path. 
#### Implements
 IAdapter Find T (RxPath, Duration) 
 See Also 
#### Reference
 Adapter Class Find Overload Ranorex Namespace