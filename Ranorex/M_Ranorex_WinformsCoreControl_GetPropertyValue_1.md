# WinformsCoreControl.GetPropertyValue Method (String)

> **Summary:** Gets the (serializable) value of the specified control property.


| | WinformsCoreControlGetPropertyValue Method (String) |
|---|---|

 
> **Summary:** Gets the (serializable) value of the specified control property.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.WinForms.Core (in Ranorex.Plugin.WinForms.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual Object GetPropertyValue(
	string name
)Public Overridable Function GetPropertyValue ( 
	name As String
) As Object
```

 
#### Parameters
 name Type: System String 
 The name of the property. 
#### Return Value
 Type: Object 
 The value of the property. Exceptions 
| Exception | Condition |
|---|---|
| [ActionFailedException](T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 See Also 
#### Reference
 WinformsCoreControl Class GetPropertyValue Overload Ranorex Namespace