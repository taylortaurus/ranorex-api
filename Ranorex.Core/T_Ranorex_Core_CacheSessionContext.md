# CacheSessionContext Class

> **Summary:** Represents a scope wherein a CacheSession is active.


| | CacheSessionContext Class |
|---|---|

 
> **Summary:** Represents a scope wherein a CacheSession is active.
 Inheritance Hierarchy System Object 
 Ranorex.Core CacheSessionContext 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class CacheSessionContext : IDisposablePublic Class CacheSessionContext
	Implements IDisposable
```

 
The CacheSessionContext type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [CacheSessionContext ](M_Ranorex_Core_CacheSessionContext__ctor.md) | Creates a new context for a CacheSession . |
| | [CacheSessionContext(Boolean)](M_Ranorex_Core_CacheSessionContext__ctor_1.md) | Creates a new context for a CacheSession . |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [IsActive](P_Ranorex_Core_CacheSessionContext_IsActive.md) | Gets a value indicating whether the current cache session is active. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Dispose](M_Ranorex_Core_CacheSessionContext_Dispose.md) | Disposes the current CacheSessionContext . If this context is the currently active CacheSessionContext , the new current context will be the context that has been replaced by this context. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](M_Ranorex_Core_CacheSessionContext_Finalize.md) | Disposes this context on finalize if [Dispose ](M_Ranorex_Core_CacheSessionContext_Dispose.md) has not been called yet. (Overrides [Object Finalize ](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Set](M_Ranorex_Core_CacheSessionContext_Set.md) | Sets the specified value in the cache for the specified key. |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [TryGetValue](M_Ranorex_Core_CacheSessionContext_TryGetValue.md) | Tries to get the value for the specified key from the cache. |

 Top See Also 
#### Reference
 Ranorex.Core Namespace