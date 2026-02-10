# Text.Select Method

> **Summary:** Selects the specified text range.


| | TextSelect Method |
|---|---|

 
> **Summary:** Selects the specified text range.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual void Select(
	int start,
	int length
)Public Overridable Sub Select ( 
	start As Integer,
	length As Integer
)
```

 
#### Parameters
 start Type: System Int32 
 The start index of the range to select. length Type: System Int32 
 The length of the range to select. Exceptions 
| Exception | Condition |
|---|---|
| [ActionFailedException](T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 See Also 
#### Reference
 Text Class Ranorex Namespace