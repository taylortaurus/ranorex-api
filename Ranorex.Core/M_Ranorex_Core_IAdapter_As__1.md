# IAdapter.As(T) Method

> **Summary:** Returns an adapter of the specified type for the underlying element of the current adapter.


| | IAdapterAsT Method |
|---|---|

 
> **Summary:** Returns an adapter of the specified type for the underlying element of the current adapter.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyT As<T>()
where T : Adapter
Function As(Of T As Adapter) As T
```

 
#### Type Parameters
 T The adapter type. The supplied type must inherit from Adapter , but most not be the Adapter type itself. 
#### Return Value
 Type: T 
 The specified adapter or null if the underlying element does not provide the capabilites required for the adapter. See Also 
#### Reference
 IAdapter Interface Ranorex.Core Namespace