# RepoItemInfo.Exists Method (Duration)

> **Summary:** Returns a value specifying whether the element for the associated repository item exists within the specified timeout.


| | RepoItemInfoExists Method (Duration) |
|---|---|

 
> **Summary:** Returns a value specifying whether the element for the associated repository item exists within the specified timeout.
 Namespace: Ranorex.Core.Repository 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic bool Exists(
	Duration waitTimeout
)Public Function Exists ( 
	waitTimeout As Duration
) As Boolean
```

 
#### Parameters
 waitTimeout Type: Ranorex Duration 
 The timeout used to search/wait for the element. The value overrides the Effective Timeout for the repository item (for that call only). 
#### Return Value
 Type: Boolean 
 True if the element for the associated repository item exists. See Also 
#### Reference
 RepoItemInfo Class Exists Overload Ranorex.Core.Repository Namespace