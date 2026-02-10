# IReportLogger Interface

> **Summary:** An interface which has to be implemented for custom loggers.


| | IReportLogger Interface |
|---|---|

 
> **Summary:** An interface which has to be implemented for custom loggers.
 Namespace: Ranorex.Core 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic interface IReportLoggerPublic Interface IReportLogger
```

 
The IReportLogger type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [PreFilterMessages](P_Ranorex_Core_IReportLogger_PreFilterMessages.md) | Determines whether the logger is called for all log message or only for messages whose report level is greater or equal than the currently set report level. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [End](M_Ranorex_Core_IReportLogger_End.md) | Ends logging. Should free all resources. |
| | [LogData](M_Ranorex_Core_IReportLogger_LogData.md) | Logs a data message. |
| | [LogText](M_Ranorex_Core_IReportLogger_LogText.md) | Logs a text message. |
| | [Start](M_Ranorex_Core_IReportLogger_Start.md) | Starts the logger. |

 Top Remarks A custom logger stores log messages and data in a custom data store in a custom format. See Also 
#### Reference
 Ranorex.Core Namespace