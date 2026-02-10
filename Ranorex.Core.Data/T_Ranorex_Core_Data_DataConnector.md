# DataConnector Class

> **Summary:** Provides the ability to load and save data from a data source.


| | DataConnector Class |
|---|---|

 
> **Summary:** Provides the ability to load and save data from a data source.
 Inheritance Hierarchy System Object 
 Ranorex.Core.Data DataConnector 
 Ranorex.Core.Data FileDataConnector 
 Ranorex.Core.Data SimpleDataConnector 
 Ranorex.Core.Data SqlDataConnector 
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic abstract class DataConnector : IDisposablePublic MustInherit Class DataConnector
	Implements IDisposable
```

 
The DataConnector type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [DataConnector(XmlNode)](M_Ranorex_Core_Data_DataConnector__ctor.md) | Initializes a new instance of the DataConnector class. |
| | [DataConnector(String, Boolean)](M_Ranorex_Core_Data_DataConnector__ctor_1.md) | Initializes a new instance of the DataConnector class. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [Id](P_Ranorex_Core_Data_DataConnector_Id.md) | Gets or sets the unique ID of the source. |
| | [IsReadOnly](P_Ranorex_Core_Data_DataConnector_IsReadOnly.md) | Gets or sets a value indicating whether this instance is read-only. |
| | [Name](P_Ranorex_Core_Data_DataConnector_Name.md) | Gets or sets the name of the source. |
| | [XmlIdentifier](P_Ranorex_Core_Data_DataConnector_XmlIdentifier.md) | Gets the unique identifier for serialization and deserialization purposes as well as factory creation. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Dispose ](M_Ranorex_Core_Data_DataConnector_Dispose.md) | Clean up any resources being used. |
| | [Dispose(Boolean)](M_Ranorex_Core_Data_DataConnector_Dispose_1.md) | Clean up any resources being used. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetXMLNode](M_Ranorex_Core_Data_DataConnector_GetXMLNode.md) | Gets an XML node containing the definition of this source. |
| | [GetXMLNodeDerived](M_Ranorex_Core_Data_DataConnector_GetXMLNodeDerived.md) | Add DataSource specific information from derived classes to the node |
| | [LoadColumns](M_Ranorex_Core_Data_DataConnector_LoadColumns.md) | Loads the data columns from the source. |
| | [LoadColumnsImpl(ColumnCollection )](M_Ranorex_Core_Data_DataConnector_LoadColumnsImpl.md) | If implemented by an inheriting class, loads the data columns from the source. |
| | [LoadColumnsImpl(ColumnCollection , Int32 )](M_Ranorex_Core_Data_DataConnector_LoadColumnsImpl_1.md) | If implemented by an inheriting class, loads the data columns from the source and the number of rows in the data source. |
| | [LoadData](M_Ranorex_Core_Data_DataConnector_LoadData.md) | Loads the data from the source. |
| | [LoadDataImpl](M_Ranorex_Core_Data_DataConnector_LoadDataImpl.md) | If implemented by an inheriting class, loads the data from the source. |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [StoreData](M_Ranorex_Core_Data_DataConnector_StoreData.md) | Stores the data to the data source. |
| | [StoreDataImpl](M_Ranorex_Core_Data_DataConnector_StoreDataImpl.md) | If implemented by an inheriting class, stores the data to the data source. |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Ranorex.Core.Data Namespace