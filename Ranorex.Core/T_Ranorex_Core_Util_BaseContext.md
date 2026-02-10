# Util.BaseContext Class

> **Summary:** A base implementation of the IDisposable interface.


| | UtilBaseContext Class |
|---|---|

 
> **Summary:** A base implementation of the [IDisposable](https://docs.microsoft.com/dotnet/api/system.idisposable) interface.
 Inheritance Hierarchy System Object 
 Ranorex.Core Util BaseContext 
 Ranorex.Core Util CursorContext 
 Ranorex.Core Util HideFormsContext 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic abstract class BaseContext : IDisposablePublic MustInherit Class BaseContext
	Implements IDisposable
```

 
The Util BaseContext type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [Util BaseContext](M_Ranorex_Core_Util_BaseContext__ctor.md) | Initializes a new instance of the Util BaseContext class |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Dispose ](M_Ranorex_Core_Util_BaseContext_Dispose.md) | Calls the [OnClose ](M_Ranorex_Core_Util_BaseContext_OnClose.md) method for this instance. |
| | [Dispose(Boolean)](M_Ranorex_Core_Util_BaseContext_Dispose_1.md) | Releases unmanaged and - optionally - managed resources. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](M_Ranorex_Core_Util_BaseContext_Finalize.md) | On garbage collection calls [Dispose ](M_Ranorex_Core_Util_BaseContext_Dispose.md) if it has not already been called. (Overrides [Object Finalize ](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [OnClose](M_Ranorex_Core_Util_BaseContext_OnClose.md) | Called when the context is closed, i.e. is disposed or goes out of scope. |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Ranorex.Core Namespace