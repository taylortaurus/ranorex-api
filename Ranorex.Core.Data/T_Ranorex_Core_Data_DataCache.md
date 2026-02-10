# DataCache Class

> **Summary:** Provides a in-memory, write-through cache for data loaded from a DataConnector.


| | DataCache Class |
|---|---|

 
> **Summary:** Provides a in-memory, write-through cache for data loaded from a [DataConnector](T_Ranorex_Core_Data_DataConnector.md).
 Inheritance Hierarchy System Object 
 Ranorex.Core.Data DataCache 
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic sealed class DataCache : IDisposablePublic NotInheritable Class DataCache
	Implements IDisposable
```

 
The DataCache type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [DataCache](M_Ranorex_Core_Data_DataCache__ctor.md) | Initializes a new instance of the DataCache class. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [Columns](P_Ranorex_Core_Data_DataCache_Columns.md) | Gets the cached data columns. |
| | [Connector](P_Ranorex_Core_Data_DataCache_Connector.md) | Gets the source this cache is associated with. |
| | [Loaded](P_Ranorex_Core_Data_DataCache_Loaded.md) | Gets a value indicating whether that data from the source is loaded. |
| | [Rows](P_Ranorex_Core_Data_DataCache_Rows.md) | Gets the cached data rows. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [ClearCache](M_Ranorex_Core_Data_DataCache_ClearCache.md) | Clears the cached [Rows](P_Ranorex_Core_Data_DataCache_Rows.md) and [Columns](P_Ranorex_Core_Data_DataCache_Columns.md). |
| | [CreateCopy](M_Ranorex_Core_Data_DataCache_CreateCopy.md) | Creates a deep copy of this data cache. |
| | [Dispose](M_Ranorex_Core_Data_DataCache_Dispose.md) | Clean up any resources being used. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Load](M_Ranorex_Core_Data_DataCache_Load.md) | Loads the data from the associated [Connector](P_Ranorex_Core_Data_DataCache_Connector.md) (see [LoadData(ColumnCollection , RowCollection )](M_Ranorex_Core_Data_DataConnector_LoadData.md)). |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Store](M_Ranorex_Core_Data_DataCache_Store.md) | Stores the data to the associated [Connector](P_Ranorex_Core_Data_DataCache_Connector.md) (see [StoreData(ColumnCollection, RowCollection)](M_Ranorex_Core_Data_DataConnector_StoreData.md)). |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Ranorex.Core.Data Namespace