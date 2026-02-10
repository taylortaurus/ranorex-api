# ExcelDataConnector Class

> **Summary:** Provides access to data in an Excel file.


| | ExcelDataConnector Class |
|---|---|

 
> **Summary:** Provides access to data in an Excel file.
 Inheritance Hierarchy System Object 
 Ranorex.Core.Data DataConnector 
 Ranorex.Core.Data FileDataConnector 
 Ranorex.Core.Data ExcelDataConnector 
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Plugin.Office (in Ranorex.Plugin.Office.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class ExcelDataConnector : FileDataConnectorPublic Class ExcelDataConnector
	Inherits FileDataConnector
```

 
The ExcelDataConnector type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [ExcelDataConnector(XmlNode)](M_Ranorex_Core_Data_ExcelDataConnector__ctor.md) | Initializes a new instance of the ExcelDataConnector class. |
| | [ExcelDataConnector(String, String, String, String, CheckState)](M_Ranorex_Core_Data_ExcelDataConnector__ctor_1.md) | Initializes a new instance of the ExcelDataConnector class. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [FileName](P_Ranorex_Core_Data_FileDataConnector_FileName.md) | Gets or sets the name of the file. (Inherited from [FileDataConnector](T_Ranorex_Core_Data_FileDataConnector.md).) |
| | [Id](P_Ranorex_Core_Data_DataConnector_Id.md) | Gets or sets the unique ID of the source. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [IncludeFile](P_Ranorex_Core_Data_ExcelDataConnector_IncludeFile.md) | Gets or sets a value specifying whether the file should be included into the associated project. (Overrides [FileDataConnector IncludeFile](P_Ranorex_Core_Data_FileDataConnector_IncludeFile.md).) |
| | [IsReadOnly](P_Ranorex_Core_Data_DataConnector_IsReadOnly.md) | Gets or sets a value indicating whether this instance is read-only. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [Name](P_Ranorex_Core_Data_DataConnector_Name.md) | Gets or sets the name of the source. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [ResolvedFileName](P_Ranorex_Core_Data_FileDataConnector_ResolvedFileName.md) | Gets the name of the resolved file that takes relative paths into account. (Inherited from [FileDataConnector](T_Ranorex_Core_Data_FileDataConnector.md).) |
| | [WorksheetName](P_Ranorex_Core_Data_ExcelDataConnector_WorksheetName.md) | Gets or sets the name of the worksheet. |
| | [WorksheetRange](P_Ranorex_Core_Data_ExcelDataConnector_WorksheetRange.md) | Gets or sets the worksheet range. |
| | [XmlIdentifier](P_Ranorex_Core_Data_ExcelDataConnector_XmlIdentifier.md) | Gets the unique identifier for serialization and deserialization purposes as well as factory creation. (Overrides [DataConnector XmlIdentifier](P_Ranorex_Core_Data_DataConnector_XmlIdentifier.md).) |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [CloseWorkBook](M_Ranorex_Core_Data_ExcelDataConnector_CloseWorkBook.md) | Closes the workbook wrapped by the IWorkbookContext |
| | [Dispose ](M_Ranorex_Core_Data_DataConnector_Dispose.md) | Clean up any resources being used. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [Dispose(Boolean)](M_Ranorex_Core_Data_DataConnector_Dispose_1.md) | Clean up any resources being used. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetWorkbookContext](M_Ranorex_Core_Data_ExcelDataConnector_GetWorkbookContext.md) | This method is used internally to get a disposable workbook context. It is not intended for to be used in your code. |
| | [GetWorkSheetNames](M_Ranorex_Core_Data_ExcelDataConnector_GetWorkSheetNames.md) | Gets a list containing the work sheet names of the specified workbookFilename . |
| | [GetWorkSheetRangeNames](M_Ranorex_Core_Data_ExcelDataConnector_GetWorkSheetRangeNames.md) | Gets a list of valid ranges from the specified the work sheet. |
| | [GetXMLNode](M_Ranorex_Core_Data_DataConnector_GetXMLNode.md) | Gets an XML node containing the definition of this source. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [GetXMLNodeDerived(XmlNode)](M_Ranorex_Core_Data_DataConnector_GetXMLNodeDerived.md) | Add DataSource specific information from derived classes to the node (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [GetXMLNodeDerived(XmlNode)](M_Ranorex_Core_Data_ExcelDataConnector_GetXMLNodeDerived.md) | Add DataSource specific information from derived classes to the node |
| | [IsExcelInstalled](M_Ranorex_Core_Data_ExcelDataConnector_IsExcelInstalled.md) | Determines whether Microsoft Excel is installed on this machine. |
| | [IsRangeValid](M_Ranorex_Core_Data_ExcelDataConnector_IsRangeValid.md) | Determines whether the specified range is a valid range in the specified workSheetName in the work book workbookFilename . |
| | [IsWorkBookValid](M_Ranorex_Core_Data_ExcelDataConnector_IsWorkBookValid.md) | Determines whether the specified workbookFilename is a valid work book. |
| | [IsWorkSheetValid](M_Ranorex_Core_Data_ExcelDataConnector_IsWorkSheetValid.md) | Determines whether the specified workSheetName is a valid work sheet in the specified workbookFilename . |
| | [LoadColumns](M_Ranorex_Core_Data_DataConnector_LoadColumns.md) | Loads the data columns from the source. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [LoadColumnsImpl(ColumnCollection )](M_Ranorex_Core_Data_ExcelDataConnector_LoadColumnsImpl.md) | Loads the data columns from the source. (Overrides [DataConnector LoadColumnsImpl(ColumnCollection )](M_Ranorex_Core_Data_DataConnector_LoadColumnsImpl.md).) |
| | [LoadColumnsImpl(ColumnCollection , Int32 )](M_Ranorex_Core_Data_ExcelDataConnector_LoadColumnsImpl_1.md) | Loads the data columns and number of rows from the source. (Overrides [DataConnector LoadColumnsImpl(ColumnCollection , Int32 )](M_Ranorex_Core_Data_DataConnector_LoadColumnsImpl_1.md).) |
| | [LoadData](M_Ranorex_Core_Data_DataConnector_LoadData.md) | Loads the data from the source. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [LoadDataImpl](M_Ranorex_Core_Data_ExcelDataConnector_LoadDataImpl.md) | Loads the data from the source. (Overrides [FileDataConnector LoadDataImpl(ColumnCollection , RowCollection )](M_Ranorex_Core_Data_FileDataConnector_LoadDataImpl.md).) |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [OnFileNameChanged](M_Ranorex_Core_Data_FileDataConnector_OnFileNameChanged.md) | Called when the filename changes (Inherited from [FileDataConnector](T_Ranorex_Core_Data_FileDataConnector.md).) |
| | [StoreData](M_Ranorex_Core_Data_DataConnector_StoreData.md) | Stores the data to the data source. (Inherited from [DataConnector](T_Ranorex_Core_Data_DataConnector.md).) |
| | [StoreDataImpl](M_Ranorex_Core_Data_ExcelDataConnector_StoreDataImpl.md) | Stores the data to the data source. Currently not supported. (Overrides [DataConnector StoreDataImpl(ColumnCollection, RowCollection)](M_Ranorex_Core_Data_DataConnector_StoreDataImpl.md).) |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top Fields 
| | Name | Description |
|---|---|---|
| | [AutoRangeLocalizedString](F_Ranorex_Core_Data_ExcelDataConnector_AutoRangeLocalizedString.md) | Translation of AutoRange property for UI Localization |
| | [FactorySerializationKey](F_Ranorex_Core_Data_ExcelDataConnector_FactorySerializationKey.md) | The unique key for serialization and factory creation (see [XmlIdentifier](P_Ranorex_Core_Data_ExcelDataConnector_XmlIdentifier.md)). |

 Top Remarks Microsoft Excel needs to be installed in order to use this source. See Also 
#### Reference
 Ranorex.Core.Data Namespace