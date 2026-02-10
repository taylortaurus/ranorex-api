# RepoItemInfo.FindAdapter(T) Method

> **Summary:** Finds and creates an adapter instance for the associated repository item.


| | RepoItemInfoFindAdapterT Method |
|---|---|

 
> **Summary:** Finds and creates an adapter instance for the associated repository item.
 Namespace: Ranorex.Core.Repository 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic T FindAdapter<T>()
where T : Adapter
Public Function FindAdapter(Of T As Adapter) As T
```

 
#### Type Parameters
 T The type of adapter to create. The supplied type must inherit from Adapter , but most not be the Adapter type itself. 
#### Return Value
 Type: T 
 An adapter for the associated repository item Exceptions 
| Exception | Condition |
|---|---|
| [ElementNotFoundException](../Ranorex/T_Ranorex_ElementNotFoundException.md) | Throws exception if the element is not found. |

 See Also 
#### Reference
 RepoItemInfo Class Ranorex.Core.Repository Namespace