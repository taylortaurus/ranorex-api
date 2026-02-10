# RepoItemInfo.WaitForExists Method

> **Summary:** Waits until the element for the associated repository item exists.


| | RepoItemInfoWaitForExists Method |
|---|---|

 
> **Summary:** Waits until the element for the associated repository item exists.
 Namespace: Ranorex.Core.Repository 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void WaitForExists(
	Duration waitTimeout
)Public Sub WaitForExists ( 
	waitTimeout As Duration
)
```

 
#### Parameters
 waitTimeout Type: Ranorex Duration 
 The time to wait for the element to exist. Exceptions 
| Exception | Condition |
|---|---|
| [RanorexException](../Ranorex/T_Ranorex_RanorexException.md) | If the timeout is reached while validating the attribute of the element or if the element does not exist. |

 See Also 
#### Reference
 RepoItemInfo Class Ranorex.Core.Repository Namespace