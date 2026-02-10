# PopupWatcher.Watch Method (RxPath, PopupPathCallback)

> **Summary:** Watches the specified repository item and invokes the specified callback when the repository item is found.


| | PopupWatcherWatch Method (RxPath, PopupPathCallback) |
|---|---|

 
> **Summary:** Watches the specified repository item and invokes the specified callback when the repository item is found.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic void Watch(
	RxPath path,
	PopupPathCallback callback
)Public Sub Watch ( 
	path As RxPath,
	callback As PopupPathCallback
)
```

 
#### Parameters
 path Type: Ranorex.Core RxPath 
 The repository item/folder to watch. callback Type: Ranorex PopupPathCallback 
 The notification callback. Remarks After adding watched items, Start needs to be called to start the watcher. See Also 
#### Reference
 PopupWatcher Class Watch Overload Ranorex Namespace