# ToolBar.Item Property

> **Summary:** Gets the Button with the specified label.


| | ToolBarItem Property |
|---|---|

 
> **Summary:** Gets the [Button](T_Ranorex_Button.md) with the specified label.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic Button this[
	string itemLabel
] { get; }Public ReadOnly Default Property Item ( 
	itemLabel As String
) As Button
	Get
```

 
#### Parameters
 itemLabel Type: System String 
 
#### Property Value
 Type: Button 
 The toolbar button. Exceptions 
| Exception | Condition |
|---|---|
| [ElementNotFoundException](T_Ranorex_ElementNotFoundException.md) | If the element is not found. |

 See Also 
#### Reference
 ToolBar Class Ranorex Namespace