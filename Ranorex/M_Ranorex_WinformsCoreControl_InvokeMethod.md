# WinformsCoreControl.InvokeMethod Method (BindingFlags, String, Object[])

> **Summary:** Invokes the specified method on the control. All parameters and the return value need to be serializable.


| | WinformsCoreControlInvokeMethod Method (BindingFlags, String, Object) |
|---|---|

 
> **Summary:** Invokes the specified method on the control. All parameters and the return value need to be serializable.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.WinForms.Core (in Ranorex.Plugin.WinForms.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Object InvokeMethod(
	BindingFlags flags,
	string name,
	Object[] args
)Public Function InvokeMethod ( 
	flags As BindingFlags,
	name As String,
	args As Object()
) As Object
```

 
#### Parameters
 flags Type: System.Reflection BindingFlags 
 A combination of flags that further specify which method to invoke. name Type: System String 
 The name of the method to invoke. args Type: System Object 
 The (serializable) values passed as parameters to the method. 
#### Return Value
 Type: Object 
 The (serializable) return value of the invoked method. Exceptions 
| Exception | Condition |
|---|---|
| [ActionFailedException](T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 See Also 
#### Reference
 WinformsCoreControl Class InvokeMethod Overload Ranorex Namespace