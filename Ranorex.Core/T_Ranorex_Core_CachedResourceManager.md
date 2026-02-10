# CachedResourceManager Class

> **Summary:** A wrapper around a default ResourceManager instance that caches retrieved objects.


| | CachedResourceManager Class |
|---|---|

 
> **Summary:** A wrapper around a default [ResourceManager](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager) instance that caches retrieved objects.
 Inheritance Hierarchy System Object 
 System.Resources ResourceManager 
 Ranorex.Core CachedResourceManager 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class CachedResourceManager : ResourceManagerPublic Class CachedResourceManager
	Inherits ResourceManager
```

 
The CachedResourceManager type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [CachedResourceManager](M_Ranorex_Core_CachedResourceManager__ctor.md) | Initializes a new instance of the CachedResourceManager class that caches retrieved objects. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [BaseName](P_Ranorex_Core_CachedResourceManager_BaseName.md) | Gets the root name of the resource files that the [ResourceManager](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager) searches for resources. (Overrides [ResourceManager BaseName](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager.basename#System_Resources_ResourceManager_BaseName).) |
| | [FallbackLocation](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager.fallbacklocation#System_Resources_ResourceManager_FallbackLocation) | Gets or sets the location from which to retrieve default fallback resources. (Inherited from [ResourceManager](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager).) |
| | [IgnoreCase](P_Ranorex_Core_CachedResourceManager_IgnoreCase.md) | Gets or sets a value indicating whether the current instance allows case-insensitive resource lookups in the [GetString(String)](M_Ranorex_Core_CachedResourceManager_GetString.md) and [GetObject(String)](M_Ranorex_Core_CachedResourceManager_GetObject.md) methods. (Overrides [ResourceManager IgnoreCase](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager.ignorecase#System_Resources_ResourceManager_IgnoreCase).) |
| | [ResourceSetType](P_Ranorex_Core_CachedResourceManager_ResourceSetType.md) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the [ResourceSet](https://docs.microsoft.com/dotnet/api/system.resources.resourceset) the [ResourceManager](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager) uses to construct a [ResourceSet](https://docs.microsoft.com/dotnet/api/system.resources.resourceset) object. (Overrides [ResourceManager ResourceSetType](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager.resourcesettype#System_Resources_ResourceManager_ResourceSetType).) |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [EnsureActive](M_Ranorex_Core_CachedResourceManager_EnsureActive.md) | Ensures that the specified original resource manager used by targetType is replaced by a CachedResourceManager instance wrapping the original instance. |
| | [Equals](M_Ranorex_Core_CachedResourceManager_Equals.md) | Determines whether the specified [Object](https://docs.microsoft.com/dotnet/api/system.object) is equal to this instance. (Overrides [Object Equals(Object)](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](M_Ranorex_Core_CachedResourceManager_GetHashCode.md) | Returns a hash code for this instance. (Overrides [Object GetHashCode ](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode).) |
| | [GetObject(String)](M_Ranorex_Core_CachedResourceManager_GetObject.md) | Returns the value of the specified [Object](https://docs.microsoft.com/dotnet/api/system.object) resource. (Overrides [ResourceManager GetObject(String)](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager.getobject#System_Resources_ResourceManager_GetObject_System_String_).) |
| | [GetObject(String, CultureInfo)](M_Ranorex_Core_CachedResourceManager_GetObject_1.md) | Gets the value of the [Object](https://docs.microsoft.com/dotnet/api/system.object) resource localized for the specified culture. (Overrides [ResourceManager GetObject(String, CultureInfo)](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager.getobject#System_Resources_ResourceManager_GetObject_System_String_System_Globalization_CultureInfo_).) |
| | [GetResourceFileName](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager.getresourcefilename#System_Resources_ResourceManager_GetResourceFileName_System_Globalization_CultureInfo_) | Generates the name of the resource file for the given [CultureInfo](https://docs.microsoft.com/dotnet/api/system.globalization.cultureinfo) object. (Inherited from [ResourceManager](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager).) |
| | [GetResourceSet](M_Ranorex_Core_CachedResourceManager_GetResourceSet.md) | Gets the [ResourceSet](https://docs.microsoft.com/dotnet/api/system.resources.resourceset) for a particular culture. (Overrides [ResourceManager GetResourceSet(CultureInfo, Boolean, Boolean)](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager.getresourceset#System_Resources_ResourceManager_GetResourceSet_System_Globalization_CultureInfo_System_Boolean_System_Boolean_).) |
| | [GetStream(String)](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager.getstream#System_Resources_ResourceManager_GetStream_System_String_) | Returns an unmanaged memory stream object from the specified resource. (Inherited from [ResourceManager](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager).) |
| | [GetStream(String, CultureInfo)](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager.getstream#System_Resources_ResourceManager_GetStream_System_String_System_Globalization_CultureInfo_) | Returns an unmanaged memory stream object from the specified resource, using the specified culture. (Inherited from [ResourceManager](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager).) |
| | [GetString(String)](M_Ranorex_Core_CachedResourceManager_GetString.md) | Returns the value of the specified [String](https://docs.microsoft.com/dotnet/api/system.string) resource. (Overrides [ResourceManager GetString(String)](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager.getstring#System_Resources_ResourceManager_GetString_System_String_).) |
| | [GetString(String, CultureInfo)](M_Ranorex_Core_CachedResourceManager_GetString_1.md) | Gets the value of the [String](https://docs.microsoft.com/dotnet/api/system.string) resource localized for the specified culture. (Overrides [ResourceManager GetString(String, CultureInfo)](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager.getstring#System_Resources_ResourceManager_GetString_System_String_System_Globalization_CultureInfo_).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [InternalGetResourceSet](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager.internalgetresourceset#System_Resources_ResourceManager_InternalGetResourceSet_System_Globalization_CultureInfo_System_Boolean_System_Boolean_) | Provides the implementation for finding a resource set. (Inherited from [ResourceManager](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ReleaseAllResources](M_Ranorex_Core_CachedResourceManager_ReleaseAllResources.md) | Tells the [ResourceManager](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager) to call [Close ](https://docs.microsoft.com/dotnet/api/system.resources.resourceset.close#System_Resources_ResourceSet_Close) on all [ResourceSet](https://docs.microsoft.com/dotnet/api/system.resources.resourceset) objects and release all resources. (Overrides [ResourceManager ReleaseAllResources ](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager.releaseallresources#System_Resources_ResourceManager_ReleaseAllResources).) |
| | [ToString](M_Ranorex_Core_CachedResourceManager_ToString.md) | Returns a [String](https://docs.microsoft.com/dotnet/api/system.string) that represents this instance. (Overrides [Object ToString ](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString).) |

 Top Fields 
| | Name | Description |
|---|---|---|
| | [BaseNameField](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager.basenamefield) | Specifies the root name of the resource files that the [ResourceManager](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager) searches for resources. (Inherited from [ResourceManager](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager).) |
| | [MainAssembly](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager.mainassembly) | Specifies the main assembly that contains the resources. (Inherited from [ResourceManager](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager).) |
| | [ResourceSets](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager.resourcesets) | **Obsolete. ** Contains a [Hashtable](https://docs.microsoft.com/dotnet/api/system.collections.hashtable) that returns a mapping from cultures to [ResourceSet](https://docs.microsoft.com/dotnet/api/system.resources.resourceset) objects. (Inherited from [ResourceManager](https://docs.microsoft.com/dotnet/api/system.resources.resourcemanager).) |

 Top See Also 
#### Reference
 Ranorex.Core Namespace