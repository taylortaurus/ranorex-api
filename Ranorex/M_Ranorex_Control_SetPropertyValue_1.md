# Control.SetPropertyValue Method (String, Object)

> **Summary:** Sets the (serializable) value of the specified control property.


| | ControlSetPropertyValue Method (String, Object) |
|---|---|

 
> **Summary:** Sets the (serializable) value of the specified control property.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.WinForms (in Ranorex.Plugin.WinForms.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual void SetPropertyValue(
	string name,
	Object value
)Public Overridable Sub SetPropertyValue ( 
	name As String,
	value As Object
)
```

 
#### Parameters
 name Type: System String 
 The name of the property. value Type: System Object 
 The value (must be serializable) to set the property to. Exceptions 
| Exception | Condition |
|---|---|
| [ActionFailedException](T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 See Also 
#### Reference
 Control Class SetPropertyValue Overload Ranorex Namespace