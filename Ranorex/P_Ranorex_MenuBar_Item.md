# MenuBar.Item Property

> **Summary:** Gets the MenuItem with the specified label.


| | MenuBarItem Property |
|---|---|

 
> **Summary:** Gets the [MenuItem](T_Ranorex_MenuItem.md) with the specified label.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic MenuItem this[
	string itemLabel
] { get; }Public ReadOnly Default Property Item ( 
	itemLabel As String
) As MenuItem
	Get
```

 
#### Parameters
 itemLabel Type: System String 
 
#### Property Value
 Type: MenuItem 
 The menu item. Exceptions 
| Exception | Condition |
|---|---|
| [ElementNotFoundException](T_Ranorex_ElementNotFoundException.md) | If no item with that label is found. |

 See Also 
#### Reference
 MenuBar Class Ranorex Namespace