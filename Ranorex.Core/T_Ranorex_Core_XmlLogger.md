# XmlLogger Class

> **Summary:** The standard Ranorex XML-logger for 2.X projects.


| | XmlLogger Class |
|---|---|

 
> **Summary:** The standard Ranorex XML-logger for 2.X projects.
 Inheritance Hierarchy System Object 
 Ranorex.Core XmlLogger 
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class XmlLogger : IReportLoggerPublic Class XmlLogger
	Implements IReportLogger
```

 
The XmlLogger type exposes the following members.
 Constructors 
| | Name | Description |
|---|---|---|
| | [XmlLogger](M_Ranorex_Core_XmlLogger__ctor.md) | Initializes a new instance of the XmlLogger class. |

 Top Properties 
| | Name | Description |
|---|---|---|
| | [AppendExisting](P_Ranorex_Core_XmlLogger_AppendExisting.md) | Gets or sets a value indicating whether log entries should be appended to an already existing logfile, or if it should be overwritten. |
| | [DefaultLogFileName](P_Ranorex_Core_XmlLogger_DefaultLogFileName.md) | Gets the default name of the XML log file. |
| | [LogFileName](P_Ranorex_Core_XmlLogger_LogFileName.md) | Gets or sets the log file name. |
| | [PreFilterMessages](P_Ranorex_Core_XmlLogger_PreFilterMessages.md) | Determines whether the logger is called for all log message or only for messages whose report level is greater or equal than the currently set report level. |
| | [RanorexReportXsl](P_Ranorex_Core_XmlLogger_RanorexReportXsl.md) | The stylesheet used for formatting XML log files. For internal use only. |
| | [ReportStylesheetUrl](P_Ranorex_Core_XmlLogger_ReportStylesheetUrl.md) | Gets or sets the URL to the XSL stylesheet used for rendering the XML report; you can use an XSL stylesheet stored on a network share ( file://pathToFile ) or in the intranet/Internet ( http://pathToStylesheet ). |
| | [Title](P_Ranorex_Core_XmlLogger_Title.md) | Gets or sets the title to use for the XML report file. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [End](M_Ranorex_Core_XmlLogger_End.md) | Ends logging. Should free all resources. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [LogData](M_Ranorex_Core_XmlLogger_LogData.md) | Logs a data message. |
| | [LogText](M_Ranorex_Core_XmlLogger_LogText.md) | Logs a text message. |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [SetReportStylesheet](M_Ranorex_Core_XmlLogger_SetReportStylesheet.md) | Sets the report XSL file content. Can be used to generate report files with custom formatting. |
| | [SetReportStylesheetFile](M_Ranorex_Core_XmlLogger_SetReportStylesheetFile.md) | Sets the name of the file to load the XSL content from. Can be used to generate report files with custom formatting. |
| | [Start](M_Ranorex_Core_XmlLogger_Start.md) | Starts the logger. |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Ranorex.Core Namespace