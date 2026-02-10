# CsvDataConnector Class

> **Summary:** Provides access to data in a CSV (Character Separated Values) file.


| | CsvDataConnector Class |
|---|---|

 
> **Summary:** Provides access to data in a CSV (Character Separated Values) file.
 Inheritance Hierarchy System Object 
 Ranorex.Core.Data DataConnector 
 Ranorex.Core.Data FileDataConnector 
 Ranorex.Core.Data CsvDataConnector 
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic sealed class CsvDataConnector : FileDataConnectorPublic NotInheritable Class CsvDataConnector
	Inherits FileDataConnector
```

 
The CsvDataConnector type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [CsvDataConnector(XmlNode)](M_Ranorex_Core_Data_CsvDataConnector__ctor.md) | Initializes a new instance of the CsvDataConnector class. |
| | [CsvDataConnector(String, String, Boolean)](M_Ranorex_Core_Data_CsvDataConnector__ctor_1.md) | Initializes a new instance of the CsvDataConnector class. |
| | [CsvDataConnector(String, String, Boolean, CheckState)](M_Ranorex_Core_Data_CsvDataConnector__ctor_2.md) | Initializes a new instance of the CsvDataConnector class. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [FileName](P_Ranorex_Core_Data_FileDataConnector_FileName.md) | Gets or sets the name of the file. (Inherited from [FileDataConnector](T_Ranorex_Core_Data_FileDataConnector.md).) |
| | [Id](P_Ranorex_Core_Data_DataConnector_Id.md) | Gets or sets the unique ID of the source. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [IncludeFile](P_Ranorex_Core_Data_CsvDataConnector_IncludeFile.md) | Gets or sets a value specifying whether the file should be included into the associated project. (Overrides [FileDataConnector IncludeFile](P_Ranorex_Core_Data_FileDataConnector_IncludeFile.md).) |
| | [IsReadOnly](P_Ranorex_Core_Data_DataConnector_IsReadOnly.md) | Gets or sets a value indicating whether this instance is read-only. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [LastParseSeparatorChar](P_Ranorex_Core_Data_CsvDataConnector_LastParseSeparatorChar.md) | Gets the separator character used when last parsing the data from the CSV file. |
| | [Name](P_Ranorex_Core_Data_DataConnector_Name.md) | Gets or sets the name of the source. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [ResolvedFileName](P_Ranorex_Core_Data_FileDataConnector_ResolvedFileName.md) | Gets the name of the resolved file that takes relative paths into account. (Inherited from [FileDataConnector](T_Ranorex_Core_Data_FileDataConnector.md).) |
| | [SeparatorChar](P_Ranorex_Core_Data_CsvDataConnector_SeparatorChar.md) | Gets or sets the separator character. |
| | [WithHeaders](P_Ranorex_Core_Data_CsvDataConnector_WithHeaders.md) | Gets or sets a value indicating whether the CSV file contains a header specifying column names. |
| | [XmlIdentifier](P_Ranorex_Core_Data_CsvDataConnector_XmlIdentifier.md) | Gets the unique identifier for serialization and deserialization purposes as well as factory creation. (Overrides [DataConnector XmlIdentifier](P_Ranorex_Core_Data_DataConnector_XmlIdentifier.md).) |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Dispose ](M_Ranorex_Core_Data_DataConnector_Dispose.md) | Clean up any resources being used. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [Dispose(Boolean)](M_Ranorex_Core_Data_DataConnector_Dispose_1.md) | Clean up any resources being used. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetXMLNode](M_Ranorex_Core_Data_DataConnector_GetXMLNode.md) | Gets an XML node containing the definition of this source. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [GetXMLNodeDerived](M_Ranorex_Core_Data_CsvDataConnector_GetXMLNodeDerived.md) | Add DataSource specific information from derived classes to the node (Overrides [DataConnector GetXMLNodeDerived(XmlNode)](M_Ranorex_Core_Data_DataConnector_GetXMLNodeDerived.md).) |
| | [LoadColumns](M_Ranorex_Core_Data_DataConnector_LoadColumns.md) | Loads the data columns from the source. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [LoadColumnsImpl(ColumnCollection )](M_Ranorex_Core_Data_CsvDataConnector_LoadColumnsImpl.md) | Loads the data columns from the CSV file. (Overrides [DataConnector LoadColumnsImpl(ColumnCollection )](M_Ranorex_Core_Data_DataConnector_LoadColumnsImpl.md).) |
| | [LoadColumnsImpl(ColumnCollection , Int32 )](M_Ranorex_Core_Data_DataConnector_LoadColumnsImpl_1.md) | If implemented by an inheriting class, loads the data columns from the source and the number of rows in the data source. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [LoadData](M_Ranorex_Core_Data_DataConnector_LoadData.md) | Loads the data from the source. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [LoadDataImpl](M_Ranorex_Core_Data_CsvDataConnector_LoadDataImpl.md) | Loads the data from the CSV file. (Overrides [FileDataConnector LoadDataImpl(ColumnCollection , RowCollection )](M_Ranorex_Core_Data_FileDataConnector_LoadDataImpl.md).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [OnFileNameChanged](M_Ranorex_Core_Data_FileDataConnector_OnFileNameChanged.md) | Called when the filename changes (Inherited from [FileDataConnector](T_Ranorex_Core_Data_FileDataConnector.md).) |
| | [StoreData(ColumnCollection, RowCollection)](M_Ranorex_Core_Data_DataConnector_StoreData.md) | Stores the data to the data source. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [StoreData(ColumnCollection, RowCollection, String)](M_Ranorex_Core_Data_CsvDataConnector_StoreData.md) | Stores the data to the CSV file. |
| | [StoreDataImpl](M_Ranorex_Core_Data_CsvDataConnector_StoreDataImpl.md) | Stores the data to the CSV file. (Overrides [DataConnector StoreDataImpl(ColumnCollection, RowCollection)](M_Ranorex_Core_Data_DataConnector_StoreDataImpl.md).) |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Ranorex.Core.Data Namespace