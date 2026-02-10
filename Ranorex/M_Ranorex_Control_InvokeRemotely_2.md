# Control.InvokeRemotely Method (RemotelyInvokedDelegate, Object, Duration)

> **Summary:** Invokes the delegate remotely at the control. All parameters and the return value need to be serializable.


| | ControlInvokeRemotely Method (RemotelyInvokedDelegate, Object, Duration) |
|---|---|

 
> **Summary:** Invokes the delegate remotely at the control. All parameters and the return value need to be serializable.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.WinForms (in Ranorex.Plugin.WinForms.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual Object InvokeRemotely(
	RemotelyInvokedDelegate deleg,
	Object inputData,
	Duration timeout
)Public Overridable Function InvokeRemotely ( 
	deleg As RemotelyInvokedDelegate,
	inputData As Object,
	timeout As Duration
) As Object
```

 
#### Parameters
 deleg Type: Ranorex RemotelyInvokedDelegate 
 The delegate to invoke at the remote control. inputData Type: System Object 
 The (serializable) input data passed to the delegate at the remote control. timeout Type: Ranorex Duration 
 The timeout for this action. The action will return after the timeout even if the delegate has not yet finished executing. 
#### Return Value
 Type: Object 
 The (serializable) return value of the remotely invoked delegate. Exceptions 
| Exception | Condition |
|---|---|
| [ActionFailedException](T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 See Also 
#### Reference
 Control Class InvokeRemotely Overload Ranorex Namespace