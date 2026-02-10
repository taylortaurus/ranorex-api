# DataProviderContext Class

> **Summary:** Provides a thread-safe context associated with a specific IDataProvider.


| | DataProviderContext Class |
|---|---|

 
> **Summary:** Provides a thread-safe context associated with a specific [IDataProvider](T_Ranorex_Core_Data_IDataProvider.md).
 Inheritance Hierarchy System Object 
 Ranorex.Core.Data DataProviderContext 
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic sealed class DataProviderContext : IDisposablePublic NotInheritable Class DataProviderContext
	Implements IDisposable
```

 
The DataProviderContext type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [DataProviderContext](M_Ranorex_Core_Data_DataProviderContext__ctor.md) | Initializes a new instance of the DataProviderContext class. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [Current](P_Ranorex_Core_Data_DataProviderContext_Current.md) | Gets the data provider for the current thread. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Dispose](M_Ranorex_Core_Data_DataProviderContext_Dispose.md) | Disposes the context by popping the [Current](P_Ranorex_Core_Data_DataProviderContext_Current.md) data provider from the stack. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Pop](M_Ranorex_Core_Data_DataProviderContext_Pop.md) | Removes the [Current](P_Ranorex_Core_Data_DataProviderContext_Current.md) data provider instance from the stack. |
| | [Push](M_Ranorex_Core_Data_DataProviderContext_Push.md) | Pushes the specified provider on the data provider stack making it the [Current](P_Ranorex_Core_Data_DataProviderContext_Current.md) data provider. |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Ranorex.Core.Data Namespace