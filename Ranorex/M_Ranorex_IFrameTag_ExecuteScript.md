# IFrameTag.ExecuteScript Method

> **Summary:** Executes javascript code inside the iframe content web document.


| | IFrameTagExecuteScript Method |
|---|---|

 
> **Summary:** Executes javascript code inside the iframe content web document.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Web (in Ranorex.Plugin.Web.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual string ExecuteScript(
	string code
)Public Overridable Function ExecuteScript ( 
	code As String
) As String
```

 
#### Parameters
 code Type: System String 
 The javascript code chunk. 
#### Return Value
 Type: String 
 The JS return statement expression result. Exceptions 
| Exception | Condition |
|---|---|
| [ActionFailedException](T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 See Also 
#### Reference
 IFrameTag Class Ranorex Namespace