# Report Class

> **Summary:** The Ranorex reporting service. Used to log messages to a number of configured loggers.


| | Report Class |
|---|---|

 
> **Summary:** The Ranorex reporting service. Used to log messages to a number of configured loggers.
 Inheritance Hierarchy System Object 
 Ranorex Report 
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class ReportPublic Class Report
```

 
The Report type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [CurrentReportLevel](P_Ranorex_Report_CurrentReportLevel.md) | **Obsolete. ** Gets or sets the current report level that is the minimum [ReportLevel](T_Ranorex_ReportLevel.md) message need to have to be included in the report. |
| | [CustomCategoryStyles](P_Ranorex_Report_CustomCategoryStyles.md) | Allows setting of custom formatting CSS styles per category. These styles override ReportLevel styles if set. |
| | [DefaultCategory](P_Ranorex_Report_DefaultCategory.md) | Gets or sets the default report category to use if not explicitly specified when reporting messages. |
| | [MinimumReportLevel](P_Ranorex_Report_MinimumReportLevel.md) | Gets or sets the current report level that is the minimum [ReportLevel](T_Ranorex_ReportLevel.md) message need to have to be included in the report. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [AttachLogger](M_Ranorex_Report_AttachLogger.md) | Attaches a custom logger to the reporting environment. |
| | [Copy(String, String)](M_Ranorex_Report_Copy_1.md) | Copies a XML or zipped XML report file and all the external files referenced by the report file to a file. This method automatically handles copying from and to zipped and unzipped report files. |
| | [Copy(ReportEnvironment, String)](M_Ranorex_Report_Copy.md) | Copies a XML or zipped XML report file and all the external files referenced by the report file to a file. This method automatically handles copying from and to zipped and unzipped report files. |
| | [CopyToFileOrFileStream(String, String, Stream)](M_Ranorex_Report_CopyToFileOrFileStream_1.md) | **Obsolete. ** Copies a XML or zipped XML report file and all the external files referenced by the report file to a file or stream. This method automatically handles copying from and to zipped and unzipped report files. |
| | [CopyToFileOrFileStream(ReportEnvironment, String, Stream)](M_Ranorex_Report_CopyToFileOrFileStream.md) | **Obsolete. ** Copies a XML or zipped XML report file and all the external files referenced by the report file to a file or stream. This method automatically handles copying from and to zipped and unzipped report files. |
| | [Debug(String)](M_Ranorex_Report_Debug.md) | Logs a debug-level message, using the default category. |
| | [Debug(String, String)](M_Ranorex_Report_Debug_1.md) | Logs a debug-level message. |
| | [DetachLogger](M_Ranorex_Report_DetachLogger.md) | Detaches a custom logger from the reporting environment. |
| | [End](M_Ranorex_Report_End.md) | Ends reporting. It is not required to explicitly call this method before shutdown. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Error(String)](M_Ranorex_Report_Error.md) | Logs an error-level message, using the default category. |
| | [Error(String, String)](M_Ranorex_Report_Error_1.md) | Logs an error-level message. |
| | [Failure(String)](M_Ranorex_Report_Failure.md) | Logs a logical failure (e.g. test step failure) message, using the default category. |
| | [Failure(String, String)](M_Ranorex_Report_Failure_1.md) | Logs a logical failure (e.g. test step failure) message. |
| | [Finalize](M_Ranorex_Report_Finalize.md) | Finalizer for automatic logger shutdown. (Overrides [Object Finalize ](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize).) |
| | [GetDependentFiles](M_Ranorex_Report_GetDependentFiles.md) | **Obsolete. ** Gets all the external files referenced by the report file. |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [HasReportDataFileExtension](M_Ranorex_Report_HasReportDataFileExtension.md) | Determines if a file name has the Ranorex Stub View report file extension. |
| | [HasReportFileExtension](M_Ranorex_Report_HasReportFileExtension.md) | Determines if a file name has the Ranorex Xml report file extension. |
| | [HasZipReportFileExtension](M_Ranorex_Report_HasZipReportFileExtension.md) | Determines if a file name has the Ranorex Zip report file extension. |
| | [Info(String)](M_Ranorex_Report_Info.md) | Logs an info-level message, using the default category. |
| | [Info(String, String)](M_Ranorex_Report_Info_1.md) | Logs an info-level message. |
| | [IsReportFile(String)](M_Ranorex_Report_IsReportFile.md) | Determines if a file is a valid Ranorex report file. |
| | [IsReportFile(String, String)](M_Ranorex_Report_IsReportFile_1.md) | Determines if a file is a valid Ranorex report file. |
| | [Link(String)](M_Ranorex_Report_Link_1.md) | Adds the specified link to the report. If the link is a relative file path or points to a file within the report directory, the linked file will also be included in zipped or copied versions of the report. |
| | [Link(String, String)](M_Ranorex_Report_Link_2.md) | Adds the specified link to the report. If the link is a relative file path or points to a file within the report directory, the linked file will also be included in zipped or copied versions of the report. |
| | [Link(ReportLevel, String, String, String, IReportMetadata )](M_Ranorex_Report_Link.md) | Adds the specified link to the report. If the link is a relative file path or points to a file within the report directory, the linked file will also be included in zipped or copied versions of the report. |
| | [Log(ReportLevel, String)](M_Ranorex_Report_Log.md) | Logs a message using the [DefaultCategory](P_Ranorex_Report_DefaultCategory.md). |
| | [Log(ReportLevel, String, String)](M_Ranorex_Report_Log_1.md) | Logs a message. |
| | [Log(ReportLevel, String, String, IReportMetadata )](M_Ranorex_Report_Log_2.md) | Logs a message. |
| | [LogData(ReportLevel, String, Object)](M_Ranorex_Report_LogData.md) | Logs a data message. |
| | [LogData(ReportLevel, String, String, Object)](M_Ranorex_Report_LogData_1.md) | Logs a data message. |
| | [LogData(ReportLevel, String, String, Object, IReportMetadata )](M_Ranorex_Report_LogData_2.md) | Logs a data message. |
| | [LogHtml(ReportLevel, String)](M_Ranorex_Report_LogHtml.md) | Logs a message using the [DefaultCategory](P_Ranorex_Report_DefaultCategory.md). The message can contain XHTML markup. |
| | [LogHtml(ReportLevel, String, String)](M_Ranorex_Report_LogHtml_1.md) | Logs a message. The message must contain valid XHTML markup. |
| | [LogHtml(ReportLevel, String, String, IReportMetadata )](M_Ranorex_Report_LogHtml_2.md) | Logs a message. The message must contain valid XHTML markup. |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [ProcessSummary(Process)](M_Ranorex_Report_ProcessSummary_2.md) | Logs a message containing a short process summary. |
| | [ProcessSummary(Int32)](M_Ranorex_Report_ProcessSummary_3.md) | Logs a message containing a short process summary. |
| | [ProcessSummary(String)](M_Ranorex_Report_ProcessSummary_4.md) | Logs a message containing a short process summary. |
| | [ProcessSummary(Element)](M_Ranorex_Report_ProcessSummary.md) | Logs a message containing a short process summary. |
| | [ProcessSummary(RepoItemInfo)](M_Ranorex_Report_ProcessSummary_1.md) | Logs a message containing a short process summary. |
| | [Screenshot ](M_Ranorex_Report_Screenshot.md) | Logs a message containing a screenshot of the whole desktop. |
| | [Screenshot(Element)](M_Ranorex_Report_Screenshot_1.md) | Logs a message containing a screenshot of a specified element. |
| | [Screenshot(String, Element)](M_Ranorex_Report_Screenshot_4.md) | Logs a message containing a screenshot of a specified element. |
| | [Screenshot(Element, Boolean)](M_Ranorex_Report_Screenshot_2.md) | Logs a message containing a screenshot of a specified element. |
| | [Screenshot(String, Element, Boolean)](M_Ranorex_Report_Screenshot_5.md) | Logs a message containing a screenshot of a specified element. |
| | [Screenshot(ReportLevel, String, String, Element, Boolean, IReportMetadata )](M_Ranorex_Report_Screenshot_3.md) | Logs a message containing a screenshot of a specified element. |
| | [Setup(ReportLevel, String, Boolean)](M_Ranorex_Report_Setup.md) | Sets up the reporting environment compatible with Ranorex version 2.X. |
| | [Setup(ReportLevel, String, Boolean, Boolean)](M_Ranorex_Report_Setup_1.md) | Sets up the reporting environment compatible with Ranorex version 2.X. |
| | [SetupDefault](M_Ranorex_Report_SetupDefault.md) | Sets up the reporting environment with [Info](F_Ranorex_ReportLevel_Info.md), XML logging and console logging enabled. |
| | [Snapshot(Element)](M_Ranorex_Report_Snapshot.md) | Creates and stores a snapshot of the specified target element and adds a link to the snapshot to the report. |
| | [Snapshot(String, Element)](M_Ranorex_Report_Snapshot_2.md) | Creates and stores a snapshot of the specified target element and adds a link to the snapshot to the report. |
| | [Snapshot(ReportLevel, String, String, Element, IReportMetadata )](M_Ranorex_Report_Snapshot_1.md) | Creates and stores a snapshot of the specified target element and adds a link to the snapshot to the report. |
| | [Start](M_Ranorex_Report_Start.md) | Starts reporting with the previously configured settings. |
| | [Success(String)](M_Ranorex_Report_Success.md) | Logs a logical success (e.g. test step success) message, using the default category. |
| | [Success(String, String)](M_Ranorex_Report_Success_1.md) | Logs a logical success (e.g. test step success) message. |
| | [SystemSummary](M_Ranorex_Report_SystemSummary.md) | Logs a message containing a short system the summary. |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Unzip](M_Ranorex_Report_Unzip.md) | Unzips a zipped XML report file (with the extension ".rxzlog") and all the external files references. |
| | [Warn(String)](M_Ranorex_Report_Warn.md) | Logs a warning-level message, using the default category. |
| | [Warn(String, String)](M_Ranorex_Report_Warn_1.md) | Logs a warning-level message. |
| | [Zip(String, String, String)](M_Ranorex_Report_Zip_1.md) | Zips the XML report file and all the external files referenced by the report file to a zip file with the extension ".rxzlog". |
| | [Zip(ReportEnvironment, String, String)](M_Ranorex_Report_Zip.md) | Zips the XML report file and all the external files referenced by the report file to a zip file with the extension ".rxzlog". |

 Top See Also 
#### Reference
 Ranorex Namespace