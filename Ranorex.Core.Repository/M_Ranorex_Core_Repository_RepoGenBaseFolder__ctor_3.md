# RepoGenBaseFolder Constructor (String, String, RepoGenBaseFolder, Duration, Nullable(Boolean), Boolean, String, String)

> **Summary:** Initializes a new instance of the RepoGenBaseFolder class.


| | RepoGenBaseFolder Constructor (String, String, RepoGenBaseFolder, Duration, NullableBoolean, Boolean, String, String) |
|---|---|

 
> **Summary:** Initializes a new instance of the [RepoGenBaseFolder](T_Ranorex_Core_Repository_RepoGenBaseFolder.md) class.
 Namespace: Ranorex.Core.Repository 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic RepoGenBaseFolder(
	string name,
	string basePath,
	RepoGenBaseFolder parentFolder,
	Duration folderSearchTimeout,
	Nullable<bool> useEnsureVisible,
	bool useCache,
	string folderId,
	string imageResourceFileName
)Public Sub New ( 
	name As String,
	basePath As String,
	parentFolder As RepoGenBaseFolder,
	folderSearchTimeout As Duration,
	useEnsureVisible As Nullable(Of Boolean),
	useCache As Boolean,
	folderId As String,
	imageResourceFileName As String
)
```

 
#### Parameters
 name Type: System String 
 The name. basePath Type: System String 
 The base path. parentFolder Type: Ranorex.Core.Repository RepoGenBaseFolder 
 The app folder. folderSearchTimeout Type: Ranorex Duration 
 The folder search timeout. useEnsureVisible Type: System Nullable Boolean 
 The value set to UseEnsureVisible of the adapter created for this folder. useCache Type: System Boolean 
 if set to true use cache. folderId Type: System String 
 The id of the associated repository folder. imageResourceFileName Type: System String 
 The image resource file name of the associated repository. See Also 
#### Reference
 RepoGenBaseFolder Class RepoGenBaseFolder Overload Ranorex.Core.Repository Namespace