# RepoItemInfo.WaitForNotExists Method

> **Summary:** Waits until the element for the associated repository item ceases to exist.


| | RepoItemInfoWaitForNotExists Method |
|---|---|

 
> **Summary:** Waits until the element for the associated repository item ceases to exist.
 Namespace: Ranorex.Core.Repository 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void WaitForNotExists(
	Duration waitTimeout
)Public Sub WaitForNotExists ( 
	waitTimeout As Duration
)
```

 
#### Parameters
 waitTimeout Type: Ranorex Duration 
 The time to wait for the element to cease to exist. Exceptions 
| Exception | Condition |
|---|---|
| [RanorexException](../Ranorex/T_Ranorex_RanorexException.md) | If the waitTimeout is reached while waiting for the item to cease to exist. |

 See Also 
#### Reference
 RepoItemInfo Class Ranorex.Core.Repository Namespace