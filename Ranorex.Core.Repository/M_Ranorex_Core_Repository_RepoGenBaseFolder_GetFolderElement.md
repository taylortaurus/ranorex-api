# RepoGenBaseFolder.GetFolderElement Method

> **Summary:** Gets the folder element and a value indicating whether the folder element was cached.


| | RepoGenBaseFolderGetFolderElement Method |
|---|---|

 
**Note: This API is now obsolete.**
 
> **Summary:** Gets the folder element and a value indicating whether the folder element was cached.
 Namespace: Ranorex.Core.Repository 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopy[ObsoleteAttribute("Create a RepoItemInfo instance instead and use its CreateAdapter method.")]
protected Element GetFolderElement(
	out bool isCached
)<ObsoleteAttribute("Create a RepoItemInfo instance instead and use its CreateAdapter method.")>
Protected Function GetFolderElement ( 
	<OutAttribute> ByRef isCached As Boolean
) As Element
```

 
#### Parameters
 isCached Type: System Boolean 
 When this method returns, contains a value indicating whether the folder element was cached. 
#### Return Value
 Type: Element 
 The folder element. See Also 
#### Reference
 RepoGenBaseFolder Class Ranorex.Core.Repository Namespace