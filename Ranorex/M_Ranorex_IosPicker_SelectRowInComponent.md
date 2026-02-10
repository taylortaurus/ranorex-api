# IosPicker.SelectRowInComponent Method

> **Summary:** Selects the row at the given index in the specified component.


| | IosPickerSelectRowInComponent Method |
|---|---|

 
> **Summary:** Selects the row at the given index in the specified component.
 Namespace: Ranorex 
 Assembly: Ranorex.Plugin.Mobile (in Ranorex.Plugin.Mobile.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic virtual void SelectRowInComponent(
	int component,
	int row
)Public Overridable Sub SelectRowInComponent ( 
	component As Integer,
	row As Integer
)
```

 
#### Parameters
 component Type: System Int32 
 The component index for the UIPicker. The first column shown in the picker has the index 0. row Type: System Int32 
 The row for a component. The first row in the column of a UIPicker has the index 0. Exceptions 
| Exception | Condition |
|---|---|
| [ActionFailedException](T_Ranorex_ActionFailedException.md) | Thrown if invoking the action failed. |

 See Also 
#### Reference
 IosPicker Class Ranorex Namespace