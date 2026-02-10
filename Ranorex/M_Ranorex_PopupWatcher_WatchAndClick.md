# PopupWatcher.WatchAndClick Method (RepoGenBaseFolder, RepoItemInfo)

> **Summary:** Watches the repository item specified by watchedItem and clicks on the item specified by clickedItem when the watched item is found.


| | PopupWatcherWatchAndClick Method (RepoGenBaseFolder, RepoItemInfo) |
|---|---|

 
> **Summary:** Watches the repository item specified by watchedItem and clicks on the item specified by clickedItem when the watched item is found.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void WatchAndClick(
	RepoGenBaseFolder watchedItem,
	RepoItemInfo clickedItem
)Public Sub WatchAndClick ( 
	watchedItem As RepoGenBaseFolder,
	clickedItem As RepoItemInfo
)
```

 
#### Parameters
 watchedItem Type: Ranorex.Core.Repository RepoGenBaseFolder 
 The repository item/folder to watch. clickedItem Type: Ranorex.Core.Repository RepoItemInfo 
 The repository item to click on when the specified watched item is found. Remarks After adding watched items, Start needs to be called to start the watcher. See Also 
#### Reference
 PopupWatcher Class WatchAndClick Overload Ranorex Namespace