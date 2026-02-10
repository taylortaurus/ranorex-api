# RepoGenBaseFolder Class

> **Summary:** The base class for all generated repository folder classes.


| | RepoGenBaseFolder Class |
|---|---|

 
> **Summary:** The base class for all generated repository folder classes.
 Inheritance Hierarchy System Object 
 Ranorex.Core.Repository RepoGenBaseFolder 
 Namespace: Ranorex.Core.Repository 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic abstract class RepoGenBaseFolder : IReportMetadataPublic MustInherit Class RepoGenBaseFolder
	Implements IReportMetadata
```

 
The RepoGenBaseFolder type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [RepoGenBaseFolder(String, String, RepoGenBaseFolder, Duration, Boolean)](M_Ranorex_Core_Repository_RepoGenBaseFolder__ctor.md) | Initializes a new instance of the RepoGenBaseFolder class. |
| | [RepoGenBaseFolder(String, String, RepoGenBaseFolder, Duration, Boolean, String)](M_Ranorex_Core_Repository_RepoGenBaseFolder__ctor_1.md) | Initializes a new instance of the RepoGenBaseFolder class. |
| | [RepoGenBaseFolder(String, String, RepoGenBaseFolder, Duration, Boolean, String, String)](M_Ranorex_Core_Repository_RepoGenBaseFolder__ctor_2.md) | Initializes a new instance of the RepoGenBaseFolder class. |
| | [RepoGenBaseFolder(String, String, RepoGenBaseFolder, Duration, Nullable Boolean , Boolean, String, String)](M_Ranorex_Core_Repository_RepoGenBaseFolder__ctor_3.md) | Initializes a new instance of the RepoGenBaseFolder class. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [AbsoluteBasePath](P_Ranorex_Core_Repository_RepoGenBaseFolder_AbsoluteBasePath.md) | The absolute base path for the folder. |
| | [BasePath](P_Ranorex_Core_Repository_RepoGenBaseFolder_BasePath.md) | The base path for the folder. |
| | [BasePathString](P_Ranorex_Core_Repository_RepoGenBaseFolder_BasePathString.md) | The base path for the folder as string. |
| | [FolderElement](P_Ranorex_Core_Repository_RepoGenBaseFolder_FolderElement.md) | **Obsolete. ** Gets the folder element. |
| | [FolderElementValid](P_Ranorex_Core_Repository_RepoGenBaseFolder_FolderElementValid.md) | Gets a value indicating whether the cached folder element is still valid. |
| | [ParentFolder](P_Ranorex_Core_Repository_RepoGenBaseFolder_ParentFolder.md) | The parent folder of this folder. |
| | [SearchTimeout](P_Ranorex_Core_Repository_RepoGenBaseFolder_SearchTimeout.md) | Gets or sets the search timeout for the folder. |
| | [UseCache](P_Ranorex_Core_Repository_RepoGenBaseFolder_UseCache.md) | Gets or sets a value indicating whether to cache the element corresponding to this folder. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetFolderElement](M_Ranorex_Core_Repository_RepoGenBaseFolder_GetFolderElement.md) | **Obsolete. ** Gets the folder element and a value indicating whether the folder element was cached. |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetMetaInfos](M_Ranorex_Core_Repository_RepoGenBaseFolder_GetMetaInfos.md) | Returns a (non read-only!) dictionary of [String](https://docs.microsoft.com/dotnet/api/system.string) key-value pairs specifying meta data for a report. |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString](M_Ranorex_Core_Repository_RepoGenBaseFolder_ToString.md) | Returns a string representation, i.e. the FullName , of this instance. (Overrides [Object ToString ](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString).) |

 Top Fields 
| | Name | Description |
|---|---|---|
| | [_selfInfo](F_Ranorex_Core_Repository_RepoGenBaseFolder__selfInfo.md) | A [RepoItemInfo](T_Ranorex_Core_Repository_RepoItemInfo.md) instance containing information about this folder. |

 Top See Also 
#### Reference
 Ranorex.Core.Repository Namespace