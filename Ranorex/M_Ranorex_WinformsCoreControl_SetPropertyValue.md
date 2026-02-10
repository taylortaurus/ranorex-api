# WinformsCoreControl.SetPropertyValue Method (BindingFlags, String, Object)

> **Summary:** Sets the (serializable) value of the specified control property.


| | WinformsCoreControlSetPropertyValue Method (BindingFlags, String, Object) |
|---|---|

 
> **Summary:** Sets the (serializable) value of the specified control property.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.WinForms.Core (in Ranorex.Plugin.WinForms.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual void SetPropertyValue(
	BindingFlags flags,
	string name,
	Object value
)Public Overridable Sub SetPropertyValue ( 
	flags As BindingFlags,
	name As String,
	value As Object
)
```

 
#### Parameters
 flags Type: System.Reflection BindingFlags 
 A combination of flags that further specify which property to set. name Type: System String 
 The name of the property. value Type: System Object 
 The value (must be serializable) to set the property to. Exceptions 
| Exception | Condition |
|---|---|
| [ActionFailedException](T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 See Also 
#### Reference
 WinformsCoreControl Class SetPropertyValue Overload Ranorex Namespace