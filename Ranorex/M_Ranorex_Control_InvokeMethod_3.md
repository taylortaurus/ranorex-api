# Control.InvokeMethod Method (String, Object[])

> **Summary:** Invokes the specified method on the control. All parameters need to be serializable.


| | ControlInvokeMethod Method (String, Object) |
|---|---|

 
> **Summary:** Invokes the specified method on the control. All parameters need to be serializable.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.WinForms (in Ranorex.Plugin.WinForms.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Object InvokeMethod(
	string name,
	Object[] args
)Public Function InvokeMethod ( 
	name As String,
	args As Object()
) As Object
```

 
#### Parameters
 name Type: System String 
 The name of the method to invoke. args Type: System Object 
 The (serializable) values passed as parameters to the method. 
#### Return Value
 Type: Object 
 The (serializable) return value of the invoked method. Exceptions 
| Exception | Condition |
|---|---|
| [ActionFailedException](T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 Remarks Use this method to invoke public instance methods on a control. See Also 
#### Reference
 Control Class InvokeMethod Overload Ranorex Namespace