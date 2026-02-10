# WinformsCoreControl.InvokeMethod Method (BindingFlags, String, Object[], Duration)

> **Summary:** Invokes the specified method on the control. All parameters and the return value need to be serializable.


| | WinformsCoreControlInvokeMethod Method (BindingFlags, String, Object, Duration) |
|---|---|

 
> **Summary:** Invokes the specified method on the control. All parameters and the return value need to be serializable.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.WinForms.Core (in Ranorex.Plugin.WinForms.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual Object InvokeMethod(
	BindingFlags flags,
	string name,
	Object[] args,
	Duration timeout
)Public Overridable Function InvokeMethod ( 
	flags As BindingFlags,
	name As String,
	args As Object(),
	timeout As Duration
) As Object
```

 
#### Parameters
 flags Type: System.Reflection BindingFlags 
 A combination of flags that further specify which method to invoke. name Type: System String 
 The name of the method to invoke. args Type: System Object 
 The (serializable) values passed as parameters to the method. timeout Type: Ranorex Duration 
 The timeout for this action. The action will return after the timeout even if the method has not yet finished executing. 
#### Return Value
 Type: Object 
 The (serializable) return value of the invoked method. Exceptions 
| Exception | Condition |
|---|---|
| [ActionFailedException](T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 See Also 
#### Reference
 WinformsCoreControl Class InvokeMethod Overload Ranorex Namespace