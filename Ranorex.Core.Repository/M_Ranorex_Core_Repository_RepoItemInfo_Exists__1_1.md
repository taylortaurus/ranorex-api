# RepoItemInfo.Exists(T) Method (T)

> **Summary:** Returns a value specifying whether the specified adapter for the associated repository item exists.


| | RepoItemInfoExistsT Method (T) |
|---|---|

 
> **Summary:** Returns a value specifying whether the specified adapter for the associated repository item exists.
 Namespace: Ranorex.Core.Repository 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic bool Exists<T>(
	out T adapter
)
where T : Adapter
Public Function Exists(Of T As Adapter) ( 
	<OutAttribute> ByRef adapter As T
) As Boolean
```

 
#### Parameters
 adapter Type: T 
 When this method returns, the adapter instance for the associated repository item, if it could be created; otherwise a null reference. 
#### Type Parameters
 T The type of adapter to create. The supplied type must inherit from Adapter , but most not be the Adapter type itself. 
#### Return Value
 Type: Boolean 
 True if the specified adapter for the associated repository item exists. See Also 
#### Reference
 RepoItemInfo Class Exists Overload Ranorex.Core.Repository Namespace