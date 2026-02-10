# RepoItemInfo.WaitForAttributeNotContains Method

> **Summary:** Waits until an element attribute of the associated repository item does not contain a specified value.


| | RepoItemInfoWaitForAttributeNotContains Method |
|---|---|

 
> **Summary:** Waits until an element attribute of the associated repository item does not contain a specified value.
 Namespace: Ranorex.Core.Repository 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void WaitForAttributeNotContains(
	Duration waitTimeout,
	string name,
	Object value
)Public Sub WaitForAttributeNotContains ( 
	waitTimeout As Duration,
	name As String,
	value As Object
)
```

 
#### Parameters
 waitTimeout Type: Ranorex Duration 
 The time in ms to wait for the attribute to not contain the specified value. name Type: System String 
 The name of the attribute to be validated. value Type: System Object 
 The value that the attribute should not contain. Exceptions 
| Exception | Condition |
|---|---|
| [RanorexException](../Ranorex/T_Ranorex_RanorexException.md) | If the associated item stops existing or if the timeout is reached. |

 See Also 
#### Reference
 RepoItemInfo Class Ranorex.Core.Repository Namespace