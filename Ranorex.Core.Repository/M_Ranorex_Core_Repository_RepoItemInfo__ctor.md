# RepoItemInfo Constructor (RepoGenBaseFolder, String, RxPath, RxPath, Duration, Nullable(Boolean), String)

> **Summary:** Creates a new instance.


| | RepoItemInfo Constructor (RepoGenBaseFolder, String, RxPath, RxPath, Duration, NullableBoolean, String) |
|---|---|

 
> **Summary:** Creates a new instance.
 Namespace: Ranorex.Core.Repository 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic RepoItemInfo(
	RepoGenBaseFolder parentFolder,
	string name,
	RxPath path,
	RxPath robustPath,
	Duration searchTimeout,
	Nullable<bool> useEnsureVisible,
	string itemId
)Public Sub New ( 
	parentFolder As RepoGenBaseFolder,
	name As String,
	path As RxPath,
	robustPath As RxPath,
	searchTimeout As Duration,
	useEnsureVisible As Nullable(Of Boolean),
	itemId As String
)
```

 
#### Parameters
 parentFolder Type: Ranorex.Core.Repository RepoGenBaseFolder 
 The parent folder of the associated repository item. name Type: System String 
 The name of the associated repository item. path Type: Ranorex.Core RxPath 
 The path of the associated repository item. robustPath Type: Ranorex.Core RxPath 
 The robust path of the associated repository item. searchTimeout Type: Ranorex Duration 
 The search timeout of the associated repository item. useEnsureVisible Type: System Nullable Boolean 
 The value set to UseEnsureVisible of the adapter created for the associated repository item. itemId Type: System String 
 The id of the associated repository item. See Also 
#### Reference
 RepoItemInfo Class RepoItemInfo Overload Ranorex.Core.Repository Namespace