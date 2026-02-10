# Adapter.Find(T) Method (RxPath)

> **Summary:** Applies a Ranorex Path to the adapter, returning instances of a specific adapter type (e.g. Role or Capability).


| | AdapterFindT Method (RxPath) |
|---|---|

 
> **Summary:** Applies a Ranorex Path to the adapter, returning instances of a specific adapter type (e.g. Role or Capability).
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic IList<T> Find<T>(
	RxPath path
)
where T : Adapter
Public Function Find(Of T As Adapter) ( 
	path As RxPath
) As IList(Of T)
```

 
#### Parameters
 path Type: Ranorex.Core RxPath 
 The RxPath to apply. 
#### Type Parameters
 T The expected adapter type. The supplied type must inherit from Adapter , but most not be the Adapter type itself. 
#### Return Value
 Type: IList T 
 The result list of the path. 
#### Implements
 IAdapter Find T (RxPath) 
 See Also 
#### Reference
 Adapter Class Find Overload Ranorex Namespace