# PopupWatcher Class

> **Summary:** Allows watching for unexpected dialogs and popups in the background. Use Watch(RepoItemInfo, PopupItemCallback) or WatchAndClick(RepoItemInfo, RepoItemInfo) to register for notifications by providing a repository item or RxPath to watch for, as well as a callback to get notified or another repository item to click on if the watched element is found.


| | PopupWatcher Class |
|---|---|

 
> **Summary:** Allows watching for unexpected dialogs and popups in the background. Use [Watch(RepoItemInfo, PopupItemCallback)](M_Ranorex_PopupWatcher_Watch_1.md) or [WatchAndClick(RepoItemInfo, RepoItemInfo)](M_Ranorex_PopupWatcher_WatchAndClick_1.md) to register for notifications by providing a repository item or RxPath to watch for, as well as a callback to get notified or another repository item to click on if the watched element is found.
 Inheritance Hierarchy System Object 
 Ranorex PopupWatcher 
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic sealed class PopupWatcher : IDisposablePublic NotInheritable Class PopupWatcher
	Implements IDisposable
```

 
The PopupWatcher type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [PopupWatcher](M_Ranorex_PopupWatcher__ctor.md) | Initializes a new instance of the PopupWatcher class. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [EnableReportMessages](P_Ranorex_PopupWatcher_EnableReportMessages.md) | Gets or sets a value indicating whether to report message when watched items are found and/or clicked. |
| | [ReportCategory](P_Ranorex_PopupWatcher_ReportCategory.md) | Gets or sets the report category used by the watcher to report messages. |
| | [RestoreActiveWindow](P_Ranorex_PopupWatcher_RestoreActiveWindow.md) | Gets or sets a value indicating whether the active window should be restored after performing the callback/click action. |
| | [UpdateInterval](P_Ranorex_PopupWatcher_UpdateInterval.md) | Gets or sets the update interval used to search for popup windows in the background. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Clear](M_Ranorex_PopupWatcher_Clear.md) | Clears all watched repository items and paths. |
| | [Dispose](M_Ranorex_PopupWatcher_Dispose.md) | Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Start](M_Ranorex_PopupWatcher_Start.md) | Starts watching for configured repository items and RxPaths in the background. |
| | [Stop](M_Ranorex_PopupWatcher_Stop.md) | Stops watching for repository items and RxPaths. |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Watch(RepoGenBaseFolder, PopupItemCallback)](M_Ranorex_PopupWatcher_Watch.md) | Watches the specified repository item and invokes the specified callback when the repository item is found. |
| | [Watch(RepoItemInfo, PopupItemCallback)](M_Ranorex_PopupWatcher_Watch_1.md) | Watches the specified repository item and invokes the specified callback when the repository item is found. |
| | [Watch(RxPath, PopupPathCallback)](M_Ranorex_PopupWatcher_Watch_2.md) | Watches the specified repository item and invokes the specified callback when the repository item is found. |
| | [WatchAndClick(RepoGenBaseFolder, RepoItemInfo)](M_Ranorex_PopupWatcher_WatchAndClick.md) | Watches the repository item specified by watchedItem and clicks on the item specified by clickedItem when the watched item is found. |
| | [WatchAndClick(RepoItemInfo, RepoItemInfo)](M_Ranorex_PopupWatcher_WatchAndClick_1.md) | Watches the repository item specified by watchedItem and clicks on the item specified by clickedItem when the watched item is found. |

 Top See Also 
#### Reference
 Ranorex Namespace