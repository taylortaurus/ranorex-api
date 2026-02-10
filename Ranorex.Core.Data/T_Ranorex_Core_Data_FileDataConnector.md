# FileDataConnector Class

> **Summary:** A base class for file based data connectors.


| | FileDataConnector Class |
|---|---|

 
> **Summary:** A base class for file based data connectors.
 Inheritance Hierarchy System Object 
 Ranorex.Core.Data DataConnector 
 Ranorex.Core.Data FileDataConnector 
 Ranorex.Core.Data CsvDataConnector 
 Ranorex.Core.Data ExcelDataConnector 
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic abstract class FileDataConnector : DataConnectorPublic MustInherit Class FileDataConnector
	Inherits DataConnector
```

 
The FileDataConnector type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [FileDataConnector(XmlNode)](M_Ranorex_Core_Data_FileDataConnector__ctor.md) | Initializes a new instance of the FileDataConnector class. |
| | [FileDataConnector(String, Boolean)](M_Ranorex_Core_Data_FileDataConnector__ctor_1.md) | Initializes a new instance of the FileDataConnector class. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [FileName](P_Ranorex_Core_Data_FileDataConnector_FileName.md) | Gets or sets the name of the file. |
| | [Id](P_Ranorex_Core_Data_DataConnector_Id.md) | Gets or sets the unique ID of the source. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [IncludeFile](P_Ranorex_Core_Data_FileDataConnector_IncludeFile.md) | Gets or sets a value specifying whether the file should be included into the associated project. |
| | [IsReadOnly](P_Ranorex_Core_Data_DataConnector_IsReadOnly.md) | Gets or sets a value indicating whether this instance is read-only. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [Name](P_Ranorex_Core_Data_DataConnector_Name.md) | Gets or sets the name of the source. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [ResolvedFileName](P_Ranorex_Core_Data_FileDataConnector_ResolvedFileName.md) | Gets the name of the resolved file that takes relative paths into account. |
| | [XmlIdentifier](P_Ranorex_Core_Data_DataConnector_XmlIdentifier.md) | Gets the unique identifier for serialization and deserialization purposes as well as factory creation. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |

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
| | [GetXMLNodeDerived](M_Ranorex_Core_Data_DataConnector_GetXMLNodeDerived.md) | Add DataSource specific information from derived classes to the node (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [LoadColumns](M_Ranorex_Core_Data_DataConnector_LoadColumns.md) | Loads the data columns from the source. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [LoadColumnsImpl(ColumnCollection )](M_Ranorex_Core_Data_DataConnector_LoadColumnsImpl.md) | If implemented by an inheriting class, loads the data columns from the source. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [LoadColumnsImpl(ColumnCollection , Int32 )](M_Ranorex_Core_Data_DataConnector_LoadColumnsImpl_1.md) | If implemented by an inheriting class, loads the data columns from the source and the number of rows in the data source. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [LoadData](M_Ranorex_Core_Data_DataConnector_LoadData.md) | Loads the data from the source. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [LoadDataImpl](M_Ranorex_Core_Data_FileDataConnector_LoadDataImpl.md) | Sets up a file watcher on the data file and creates instances for the columns and rows arguments. (Overrides [DataConnector LoadDataImpl(ColumnCollection , RowCollection )](M_Ranorex_Core_Data_DataConnector_LoadDataImpl.md).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [OnFileNameChanged](M_Ranorex_Core_Data_FileDataConnector_OnFileNameChanged.md) | Called when the filename changes |
| | [ResolveFilename(String)](M_Ranorex_Core_Data_FileDataConnector_ResolveFilename.md) | Resolves the specified file name taking relative paths into account. |
| | [ResolveFilename(String, Boolean)](M_Ranorex_Core_Data_FileDataConnector_ResolveFilename_1.md) | Resolves the specified file name taking relative paths into account. |
| | [StoreData](M_Ranorex_Core_Data_DataConnector_StoreData.md) | Stores the data to the data source. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [StoreDataImpl](M_Ranorex_Core_Data_DataConnector_StoreDataImpl.md) | If implemented by an inheriting class, stores the data to the data source. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Ranorex.Core.Data Namespace