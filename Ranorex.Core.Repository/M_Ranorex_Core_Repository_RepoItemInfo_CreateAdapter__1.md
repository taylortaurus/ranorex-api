# RepoItemInfo.CreateAdapter(T) Method (Boolean)

> **Summary:** Creates an adapter instance for the associated repository item.


| | RepoItemInfoCreateAdapterT Method (Boolean) |
|---|---|

 
> **Summary:** Creates an adapter instance for the associated repository item.
 Namespace: Ranorex.Core.Repository 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic T CreateAdapter<T>(
	bool throwException
)
where T : Adapter
Public Function CreateAdapter(Of T As Adapter) ( 
	throwException As Boolean
) As T
```

 
#### Parameters
 throwException Type: System Boolean 
 A value indicating whether to throw an exception if creating an adapter failed. 
#### Type Parameters
 T The type of adapter to create. The supplied type must inherit from Adapter , but most not be the Adapter type itself. 
#### Return Value
 Type: T 
 An adapter for the associated repository item or null if creating an adapter failed and throwException is false . See Also 
#### Reference
 RepoItemInfo Class CreateAdapter Overload Ranorex.Core.Repository Namespace