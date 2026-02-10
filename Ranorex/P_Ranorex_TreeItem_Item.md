# TreeItem.Item Property

> **Summary:** Gets the TreeItem with the specified item label.


| | TreeItemItem Property |
|---|---|

 
> **Summary:** Gets the [TreeItem](T_Ranorex_TreeItem.md) with the specified item label.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic TreeItem this[
	string itemLabel
] { get; }Public ReadOnly Default Property Item ( 
	itemLabel As String
) As TreeItem
	Get
```

 
#### Parameters
 itemLabel Type: System String 
 
#### Property Value
 Type: TreeItem 
 The list item. Exceptions 
| Exception | Condition |
|---|---|
| [ElementNotFoundException](T_Ranorex_ElementNotFoundException.md) | If no item with that label is found. |

 See Also 
#### Reference
 TreeItem Class Ranorex Namespace