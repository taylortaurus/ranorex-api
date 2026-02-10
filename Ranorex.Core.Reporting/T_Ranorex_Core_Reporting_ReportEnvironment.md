# ReportEnvironment Class

> **Summary:** Provides access to all files dependent to a specific report and allows to configure placement options for these files.


| | ReportEnvironment Class |
|---|---|

 
> **Summary:** Provides access to all files dependent to a specific report and allows to configure placement options for these files.
 Inheritance Hierarchy System Object 
 Ranorex.Core.Reporting ReportEnvironment 
 Namespace: Ranorex.Core.Reporting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic class ReportEnvironmentPublic Class ReportEnvironment
```

 
The ReportEnvironment type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [CustomFilesDirectory](P_Ranorex_Core_Reporting_ReportEnvironment_CustomFilesDirectory.md) | Directory which contains a custom report template. |
| | [HasReferenceFile](P_Ranorex_Core_Reporting_ReportEnvironment_HasReferenceFile.md) | True if report has external referenced files. |
| | [IsZippedReport](P_Ranorex_Core_Reporting_ReportEnvironment_IsZippedReport.md) | True if report is zipped |
| | [ReportDataFileName](P_Ranorex_Core_Reporting_ReportEnvironment_ReportDataFileName.md) | Filename of the report xml-Datafile. |
| | [ReportDataFilePath](P_Ranorex_Core_Reporting_ReportEnvironment_ReportDataFilePath.md) | Full path of the report xml-Datafile. (e.g. test.rxlog.data) |
| | [ReportFileDirectory](P_Ranorex_Core_Reporting_ReportEnvironment_ReportFileDirectory.md) | Directory which contains the report. |
| | [ReportName](P_Ranorex_Core_Reporting_ReportEnvironment_ReportName.md) | Report name created from pattern (e.g. TestReport_20121009_151258). |
| | [ReportScreenshotFolderName](P_Ranorex_Core_Reporting_ReportEnvironment_ReportScreenshotFolderName.md) | Name of the folder where screenshots are placed. |
| | [ReportScreenshotFolderPath](P_Ranorex_Core_Reporting_ReportEnvironment_ReportScreenshotFolderPath.md) | Absolute path to the screenshot folder. |
| | [ReportScreenshotRelativPath](P_Ranorex_Core_Reporting_ReportEnvironment_ReportScreenshotRelativPath.md) | Relative path of the screenshot folder. |
| | [ReportVideoFolderName](P_Ranorex_Core_Reporting_ReportEnvironment_ReportVideoFolderName.md) | Name of the folder where videos are placed. |
| | [ReportVideoFolderPath](P_Ranorex_Core_Reporting_ReportEnvironment_ReportVideoFolderPath.md) | Absolute path to the video folder. |
| | [ReportViewFileName](P_Ranorex_Core_Reporting_ReportEnvironment_ReportViewFileName.md) | Filename of the report View-File. (e.g. test.rxlog) |
| | [ReportViewFilePath](P_Ranorex_Core_Reporting_ReportEnvironment_ReportViewFilePath.md) | Full path to the report View-File. |
| | [ReportZipFilePath](P_Ranorex_Core_Reporting_ReportEnvironment_ReportZipFilePath.md) | Full path of the zipped report. (e.g. test.rxzlog) |
| | [UseScreenshotFolder](P_Ranorex_Core_Reporting_ReportEnvironment_UseScreenshotFolder.md) | **Obsolete. ** This property is only needed for backwards compatibility with Automation Helpers. Since a screenshot folder is always used, this property is no longer settable and always returns true. |
| | [UseSnapshotFolder](P_Ranorex_Core_Reporting_ReportEnvironment_UseSnapshotFolder.md) | **Obsolete. ** This property is only needed for backwards compatibility with Automation Helpers. Since a snapshot folder is always used, this property is no longer settable and always returns true. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Create](M_Ranorex_Core_Reporting_ReportEnvironment_Create.md) | Creates report environment from filename, path and path to report template. |
| | [CreateFromDataFilename](M_Ranorex_Core_Reporting_ReportEnvironment_CreateFromDataFilename.md) | Creates report environment from full Data-File path and path to report template. |
| | [CreateFromViewFilename](M_Ranorex_Core_Reporting_ReportEnvironment_CreateFromViewFilename.md) | Creates report environment from full View-File path and path to report template. |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.object.equals#System_Object_Equals_System_Object_) | Determines whether the specified object is equal to the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [Finalize](https://docs.microsoft.com/dotnet/api/system.object.finalize#System_Object_Finalize) | Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetDependentFiles](M_Ranorex_Core_Reporting_ReportEnvironment_GetDependentFiles.md) | Get a list of all files which belong to the report environment. This covers default ranorex ressource files (e.g. View-File, XSL-Transformation file, png ressources, all files referenced by the report data-file or explicit reference-file and all files contained in the custom report file directory (if defined). |
| | [GetDependentFilesWithQualifiers](M_Ranorex_Core_Reporting_ReportEnvironment_GetDependentFilesWithQualifiers.md) | Get a list of all files which belong to the report environment. This covers default ranorex resource files (e.g. View-File, XSL-Transformation file, png resources, all files referenced by the report data-file or explicit reference-file and all files contained in the custom report file directory (if defined). |
| | [GetHashCode](https://docs.microsoft.com/dotnet/api/system.object.gethashcode#System_Object_GetHashCode) | Serves as the default hash function. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [GetType](https://docs.microsoft.com/dotnet/api/system.object.gettype#System_Object_GetType) | Gets the [Type](https://docs.microsoft.com/dotnet/api/system.type) of the current instance. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [IsLegacyReport](M_Ranorex_Core_Reporting_ReportEnvironment_IsLegacyReport.md) | Checks if report environment points to legacy report. |
| | [IsReportDataFile](M_Ranorex_Core_Reporting_ReportEnvironment_IsReportDataFile.md) | Checks if file has report data extension. |
| | [MemberwiseClone](https://docs.microsoft.com/dotnet/api/system.object.memberwiseclone#System_Object_MemberwiseClone) | Creates a shallow copy of the current [Object](https://docs.microsoft.com/dotnet/api/system.object). (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |
| | [SaveExternals](M_Ranorex_Core_Reporting_ReportEnvironment_SaveExternals.md) | Saves all external file to the report root directory. This covers default ranorex ressource files (e.g. View-File, XSL-Transformation file, png ressources or all files contained in the custom report file directory (if defined). |
| | [ToString](https://docs.microsoft.com/dotnet/api/system.object.tostring#System_Object_ToString) | Returns a string that represents the current object. (Inherited from [Object](https://docs.microsoft.com/dotnet/api/system.object).) |

 Top See Also 
#### Reference
 Ranorex.Core.Reporting Namespace