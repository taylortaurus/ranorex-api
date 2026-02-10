# RepoItemInfo.WaitForAttributeNotEqual Method

> **Summary:** Waits until an element attribute of the associated repository item does not equal a specified value.


| | RepoItemInfoWaitForAttributeNotEqual Method |
|---|---|

 
> **Summary:** Waits until an element attribute of the associated repository item does not equal a specified value.
 Namespace: Ranorex.Core.Repository 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void WaitForAttributeNotEqual(
	Duration waitTimeout,
	string name,
	Object value
)Public Sub WaitForAttributeNotEqual ( 
	waitTimeout As Duration,
	name As String,
	value As Object
)
```

 
#### Parameters
 waitTimeout Type: Ranorex Duration 
 The time in ms to wait for the attribute to not equal the specified value. name Type: System String 
 The name of the attribute to be validated. value Type: System Object 
 The value that the attribute should not equal. Exceptions 
| Exception | Condition |
|---|---|
| [RanorexException](../Ranorex/T_Ranorex_RanorexException.md) | If the associated item stops existing or if the timeout is reached. |

 See Also 
#### Reference
 RepoItemInfo Class Ranorex.Core.Repository Namespace