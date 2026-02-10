# Ranorex.Core.Data Namespace

> **Summary:** Provides classes and functionality related to data-driven testing.


| | Ranorex.Core.Data Namespace |
|---|---|

 
> **Summary:** Provides classes and functionality related to data-driven testing.
 Classes 
| | Class | Description |
|---|---|---|
| | [Column](T_Ranorex_Core_Data_Column.md) | Represents a column in a data table. |
| | [ColumnCollection](T_Ranorex_Core_Data_ColumnCollection.md) | Represents a collection of [Column](T_Ranorex_Core_Data_Column.md) instances. |
| | [CsvDataConnector](T_Ranorex_Core_Data_CsvDataConnector.md) | Provides access to data in a CSV (Character Separated Values) file. |
| | [DataCache](T_Ranorex_Core_Data_DataCache.md) | Provides a in-memory, write-through cache for data loaded from a [DataConnector](T_Ranorex_Core_Data_DataConnector.md). |
| | [DataConnector](T_Ranorex_Core_Data_DataConnector.md) | Provides the ability to load and save data from a data source. |
| | [DataConnectorFactory](T_Ranorex_Core_Data_DataConnectorFactory.md) | Provides a generic way to create [DataConnector](T_Ranorex_Core_Data_DataConnector.md)s. |
| | [DataContext](T_Ranorex_Core_Data_DataContext.md) | Provides a context to enumerate through data from cascaded sources. |
| | [DataException](T_Ranorex_Core_Data_DataException.md) | Exception that is thrown if data cannot be retrieved from a data source or cannot be converted to the required type. |
| | [DataProviderContext](T_Ranorex_Core_Data_DataProviderContext.md) | Provides a thread-safe context associated with a specific [IDataProvider](T_Ranorex_Core_Data_IDataProvider.md). |
| | [DataProviderContext DummyDataProvider](T_Ranorex_Core_Data_DataProviderContext_DummyDataProvider.md) | A dummy [IDataProvider](T_Ranorex_Core_Data_IDataProvider.md) implementation that does provide any data. |
| | [ExcelDataConnector](T_Ranorex_Core_Data_ExcelDataConnector.md) | Provides access to data in an Excel file. |
| | [FileDataConnector](T_Ranorex_Core_Data_FileDataConnector.md) | A base class for file based data connectors. |
| | [Row](T_Ranorex_Core_Data_Row.md) | Represents a row in a data table. |
| | [RowCollection](T_Ranorex_Core_Data_RowCollection.md) | Represents a collection of [Row](T_Ranorex_Core_Data_Row.md) instances. |
| | [SimpleDataConnector](T_Ranorex_Core_Data_SimpleDataConnector.md) | A simple data source that holds its data in memory. The data is loaded from and stored in the data source XML definition which allows to embed it into a test suite definition file. |
| | [SimpleDataProvider](T_Ranorex_Core_Data_SimpleDataProvider.md) | A simple [IDataProvider](T_Ranorex_Core_Data_IDataProvider.md) implementation using a dictionary. |
| | [SqlDataConnector](T_Ranorex_Core_Data_SqlDataConnector.md) | Provides access to data stored in SQL (Structured Query Language) databases. |

 Interfaces 
| | Interface | Description |
|---|---|---|
| | [IDataContext](T_Ranorex_Core_Data_IDataContext.md) | Provides an interface for a context to enumerate through data from cascaded sources. |
| | [IDataProvider](T_Ranorex_Core_Data_IDataProvider.md) | An abstract data provider for variable binding. |
| | [IWorkbookContext](T_Ranorex_Core_Data_IWorkbookContext.md) | A disposable context for a work book to help ensure that the COM objects get released. |

 Delegates 
| | Delegate | Description |
|---|---|---|
| | [DataConnectorFactory CreateDataSource](T_Ranorex_Core_Data_DataConnectorFactory_CreateDataSource.md) | A method creating a data source from an XML structure. |

