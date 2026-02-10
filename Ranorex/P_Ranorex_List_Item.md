# List.Item Property

> **Summary:** Gets the ListItem with the specified item label.


| | ListItem Property |
|---|---|

 
> **Summary:** Gets the [ListItem](T_Ranorex_ListItem.md) with the specified item label.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic ListItem this[
	string itemLabel
] { get; }Public ReadOnly Default Property Item ( 
	itemLabel As String
) As ListItem
	Get
```

 
#### Parameters
 itemLabel Type: System String 
 
#### Property Value
 Type: ListItem 
 The list item. Exceptions 
| Exception | Condition |
|---|---|
| [ElementNotFoundException](T_Ranorex_ElementNotFoundException.md) | If no item with that label is found. |

 See Also 
#### Reference
 List Class Ranorex Namespace