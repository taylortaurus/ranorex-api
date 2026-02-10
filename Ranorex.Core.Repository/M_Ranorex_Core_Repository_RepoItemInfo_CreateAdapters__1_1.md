# RepoItemInfo.CreateAdapters(T) Method (Duration)

> **Summary:** Creates adapter instances for all elements found for the associated repository item's path.


| | RepoItemInfoCreateAdaptersT Method (Duration) |
|---|---|

 
> **Summary:** Creates adapter instances for all elements found for the associated repository item's path.
 Namespace: Ranorex.Core.Repository 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic IList<T> CreateAdapters<T>(
	Duration waitTimeout
)
where T : Adapter
Public Function CreateAdapters(Of T As Adapter) ( 
	waitTimeout As Duration
) As IList(Of T)
```

 
#### Parameters
 waitTimeout Type: Ranorex Duration 
 The timeout used to search/wait for the elements. The value overrides the Effective Timeout for the repository item (for that call only). 
#### Type Parameters
 T The type of adapters to create. The supplied type must inherit from Adapter , but most not be the Adapter type itself. 
#### Return Value
 Type: IList T 
 A list of adapters for all elements found for the associated repository item's path. Remarks The results of this method may depend on whether folders in the hierarchy use caching. See Also 
#### Reference
 RepoItemInfo Class CreateAdapters Overload Ranorex.Core.Repository Namespace