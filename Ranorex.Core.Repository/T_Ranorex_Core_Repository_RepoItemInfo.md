# RepoItemInfo Class

> **Summary:** Contains information about a RepositoryItem.


| | RepoItemInfo Class |
|---|---|

 
> **Summary:** Contains information about a RepositoryItem .
 Inheritance Hierarchy System Object 
 Ranorex.Core.Repository RepoItemInfo 
 Namespace: Ranorex.Core.Repository 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class RepoItemInfo : IReportMetadataPublic Class RepoItemInfo
	Implements IReportMetadata
```

 
The RepoItemInfo type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [RepoItemInfo(RepoGenBaseFolder, String, RxPath, Duration, Nullable Boolean )](M_Ranorex_Core_Repository_RepoItemInfo__ctor_1.md) | Creates a new instance. |
| | [RepoItemInfo(RepoGenBaseFolder, String, RxPath, Duration, Nullable Boolean , String)](M_Ranorex_Core_Repository_RepoItemInfo__ctor_2.md) | Creates a new instance. |
| | [RepoItemInfo(RepoGenBaseFolder, String, RxPath, RxPath, Duration, Nullable Boolean , String)](M_Ranorex_Core_Repository_RepoItemInfo__ctor.md) | Creates a new instance. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [AbsolutePath](P_Ranorex_Core_Repository_RepoItemInfo_AbsolutePath.md) | Gets the absolute path of the associated repository item. |
| | [Children](P_Ranorex_Core_Repository_RepoItemInfo_Children.md) | Gets the children of this repository item. |
| | [FullName](P_Ranorex_Core_Repository_RepoItemInfo_FullName.md) | Gets the name of the associated repository item preceded by the names of all folders that are parents of this item in a namespace-like representation, i.e. "AppFolder.RootedFolder.Folder.Item". |
| | [Name](P_Ranorex_Core_Repository_RepoItemInfo_Name.md) | Gets the name of the associated repository item. |
| | [ParentFolder](P_Ranorex_Core_Repository_RepoItemInfo_ParentFolder.md) | Gets the parent folder of the associated repository item. |
| | [Path](P_Ranorex_Core_Repository_RepoItemInfo_Path.md) | Gets the path of the associated repository item (relative to its parent folder). |
| | [RobustPath](P_Ranorex_Core_Repository_RepoItemInfo_RobustPath.md) | Gets the robust path of the associated repository item (relative to its parent folder). |
| | [SearchTimeout](P_Ranorex_Core_Repository_RepoItemInfo_SearchTimeout.md) | Gets the search timeout of the associated repository item (relative to its parent folder). |
| | [UseEnsureVisible](P_Ranorex_Core_Repository_RepoItemInfo_UseEnsureVisible.md) | Gets the value set to [UseEnsureVisible](../Ranorex/P_Ranorex_Adapter_UseEnsureVisible.md) of the adapter created for the associated repository item. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [CreateAdapter T (Boolean)](M_Ranorex_Core_Repository_RepoItemInfo_CreateAdapter__1.md) | Creates an adapter instance for the associated repository item. |
| | [CreateAdapter T (Boolean, Duration)](M_Ranorex_Core_Repository_RepoItemInfo_CreateAdapter__1_1.md) | Creates an adapter instance for the associated repository item. |
| | [CreateAdapters T ](M_Ranorex_Core_Repository_RepoItemInfo_CreateAdapters__1.md) | Creates adapter instances for all elements found for the associated repository item's path. |
| | [CreateAdapters T (Duration)](M_Ranorex_Core_Repository_RepoItemInfo_CreateAdapters__1_1.md) | Creates adapter instances for all elements found for the associated repository item's path. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Exists ](M_Ranorex_Core_Repository_RepoItemInfo_Exists.md) | Returns a value specifying whether the element for the associated repository item exists. |
| | [Exists(Duration)](M_Ranorex_Core_Repository_RepoItemInfo_Exists_1.md) | Returns a value specifying whether the element for the associated repository item exists within the specified timeout. |
| | [Exists T (T )](M_Ranorex_Core_Repository_RepoItemInfo_Exists__1_1.md) | Returns a value specifying whether the specified adapter for the associated repository item exists. |
| | [Exists T (Duration, T )](M_Ranorex_Core_Repository_RepoItemInfo_Exists__1.md) | Returns a value specifying whether the specified adapter for the associated repository item exists within the specified timeout. |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [FindAdapter T ](M_Ranorex_Core_Repository_RepoItemInfo_FindAdapter__1.md) | Finds and creates an adapter instance for the associated repository item. |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetImage(String)](M_Ranorex_Core_Repository_RepoItemInfo_GetImage.md) | Gets an image by ID. |
| | [GetImage(String, Rectangle)](M_Ranorex_Core_Repository_RepoItemInfo_GetImage_1.md) | Crops the given image by the specified ID and rectangle. |
| | [GetMetaInfos](M_Ranorex_Core_Repository_RepoItemInfo_GetMetaInfos.md) | Returns a (non read-only!) dictionary of [String](https://docs.microsoft.com/dotnet/api/system.string) key-value pairs specifying meta data for a report. |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ToString](M_Ranorex_Core_Repository_RepoItemInfo_ToString.md) | Returns a string representation, i.e. the [FullName](P_Ranorex_Core_Repository_RepoItemInfo_FullName.md), of this instance. (Overrides [Object ToString ](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString).) |
| | [WaitForAttributeContains](M_Ranorex_Core_Repository_RepoItemInfo_WaitForAttributeContains.md) | Waits until an element attribute of the associated repository item contains a specified value. |
| | [WaitForAttributeEqual](M_Ranorex_Core_Repository_RepoItemInfo_WaitForAttributeEqual.md) | Waits until an element attribute of the associated repository item equals a specified value. |
| | [WaitForAttributeNotContains](M_Ranorex_Core_Repository_RepoItemInfo_WaitForAttributeNotContains.md) | Waits until an element attribute of the associated repository item does not contain a specified value. |
| | [WaitForAttributeNotEqual](M_Ranorex_Core_Repository_RepoItemInfo_WaitForAttributeNotEqual.md) | Waits until an element attribute of the associated repository item does not equal a specified value. |
| | [WaitForExists](M_Ranorex_Core_Repository_RepoItemInfo_WaitForExists.md) | Waits until the element for the associated repository item exists. |
| | [WaitForNotExists](M_Ranorex_Core_Repository_RepoItemInfo_WaitForNotExists.md) | Waits until the element for the associated repository item ceases to exist. |

 Top See Also 
#### Reference
 Ranorex.Core.Repository Namespace