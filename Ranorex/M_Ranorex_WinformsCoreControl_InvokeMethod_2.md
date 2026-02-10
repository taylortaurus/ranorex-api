# WinformsCoreControl.InvokeMethod Method (String)

> **Summary:** Invokes the specified method on the control.


| | WinformsCoreControlInvokeMethod Method (String) |
|---|---|

 
> **Summary:** Invokes the specified method on the control.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.WinForms.Core (in Ranorex.Plugin.WinForms.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Object InvokeMethod(
	string name
)Public Function InvokeMethod ( 
	name As String
) As Object
```

 
#### Parameters
 name Type: System String 
 The name of the method to invoke. 
#### Return Value
 Type: Object 
 The (serializable) return value of the invoked method. Exceptions 
| Exception | Condition |
|---|---|
| [ActionFailedException](T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 Remarks Use this method to invoke public instance methods without arguments on a control. See Also 
#### Reference
 WinformsCoreControl Class InvokeMethod Overload Ranorex Namespace