# PopupItemCallback Delegate

> **Summary:** A callback to notify the client of unexpected dialogs/popups.


| | PopupItemCallback Delegate |
|---|---|

 
> **Summary:** A callback to notify the client of unexpected dialogs/popups.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic delegate void PopupItemCallback(
	RepoItemInfo info,
	Element target
)Public Delegate Sub PopupItemCallback ( 
	info As RepoItemInfo,
	target As Element
)
```

 
#### Parameters
 info Type: Ranorex.Core.Repository RepoItemInfo 
 The info originally specified. target Type: Ranorex.Core Element 
 The target element found. See Also 
#### Reference
 Ranorex Namespace