# WinformsCoreControl.Item Property

> **Summary:** Gets or sets the (serializable) value of the specified control property.


| | WinformsCoreControlItem Property |
|---|---|

 
> **Summary:** Gets or sets the (serializable) value of the specified control property.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.WinForms.Core (in Ranorex.Plugin.WinForms.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Object this[
	string name
] { get; set; }Public Default Property Item ( 
	name As String
) As Object
	Get
	Set
```

 
#### Parameters
 name Type: System String 
 The name of the property. 
#### Property Value
 Type: Object 
 The value of the property. Exceptions 
| Exception | Condition |
|---|---|
| [ActionFailedException](T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 Remarks The getter of this property calls the GetPropertyValue(String) method, the setter calls the SetPropertyValue(String, Object) method. See Also 
#### Reference
 WinformsCoreControl Class Ranorex Namespace