# RepoItemInfo.Exists(T) Method (Duration, T)

> **Summary:** Returns a value specifying whether the specified adapter for the associated repository item exists within the specified timeout.


| | RepoItemInfoExistsT Method (Duration, T) |
|---|---|

 
> **Summary:** Returns a value specifying whether the specified adapter for the associated repository item exists within the specified timeout.
 Namespace: Ranorex.Core.Repository 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic bool Exists<T>(
	Duration waitTimeout,
	out T adapter
)
where T : Adapter
Public Function Exists(Of T As Adapter) ( 
	waitTimeout As Duration,
	<OutAttribute> ByRef adapter As T
) As Boolean
```

 
#### Parameters
 waitTimeout Type: Ranorex Duration 
 The timeout used to search/wait for the element. The value overrides the Effective Timeout for the repository item (for that call only). adapter Type: T 
 When this method returns, the adapter instance for the associated repository item, if it could be created; otherwise a null reference. 
#### Type Parameters
 T The type of adapter to create. The supplied type must inherit from Adapter , but most not be the Adapter type itself. 
#### Return Value
 Type: Boolean 
 True if the specified adapter for the associated repository item exists. See Also 
#### Reference
 RepoItemInfo Class Exists Overload Ranorex.Core.Repository Namespace