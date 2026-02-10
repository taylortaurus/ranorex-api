# TabPageList.Item Property

> **Summary:** Gets the TabPage with the specified title.


| | TabPageListItem Property |
|---|---|

 
> **Summary:** Gets the [TabPage](T_Ranorex_TabPage.md) with the specified title.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic TabPage this[
	string tabPageTitle
] { get; }Public ReadOnly Default Property Item ( 
	tabPageTitle As String
) As TabPage
	Get
```

 
#### Parameters
 tabPageTitle Type: System String 
 
#### Property Value
 Type: TabPage 
 The tab page. Exceptions 
| Exception | Condition |
|---|---|
| [ElementNotFoundException](T_Ranorex_ElementNotFoundException.md) | If no tab page with that title is found. |

 See Also 
#### Reference
 TabPageList Class Ranorex Namespace