# PopupWatcher.Watch Method (RepoItemInfo, PopupItemCallback)

> **Summary:** Watches the specified repository item and invokes the specified callback when the repository item is found.


| | PopupWatcherWatch Method (RepoItemInfo, PopupItemCallback) |
|---|---|

 
> **Summary:** Watches the specified repository item and invokes the specified callback when the repository item is found.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void Watch(
	RepoItemInfo watchedItem,
	PopupItemCallback callback
)Public Sub Watch ( 
	watchedItem As RepoItemInfo,
	callback As PopupItemCallback
)
```

 
#### Parameters
 watchedItem Type: Ranorex.Core.Repository RepoItemInfo 
 The repository item/folder to watch. callback Type: Ranorex PopupItemCallback 
 The notification callback. Remarks After adding watched items, Start needs to be called to start the watcher. See Also 
#### Reference
 PopupWatcher Class Watch Overload Ranorex Namespace