# IWorkbookContext Interface

> **Summary:** A disposable context for a work book to help ensure that the COM objects get released.


| | IWorkbookContext Interface |
|---|---|

 
> **Summary:** A disposable context for a work book to help ensure that the COM objects get released.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Plugin.Office (in Ranorex.Plugin.Office.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic interface IWorkbookContext : IDisposable, 
	IEquatable<IWorkbookContext>Public Interface IWorkbookContext
	Inherits IDisposable, IEquatable(Of IWorkbookContext)
```

 
The IWorkbookContext type exposes the following members.
 Properties 
| | Name | Description |
|---|---|---|
| | [FileName](P_Ranorex_Core_Data_IWorkbookContext_FileName.md) | Gets the file name of the workbook for the this IWorkbookContext instance. |
| | [Workbook](P_Ranorex_Core_Data_IWorkbookContext_Workbook.md) | Gets the ExcelWorkBook instance for this IWorkbookContext. |

 Top Methods 
| | Name | Description |
|---|---|---|
| | [Dispose](https://docs.microsoft.com/dotnet/api/system.idisposable.dispose#System_IDisposable_Dispose) | Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources. (Inherited from [IDisposable](https://docs.microsoft.com/dotnet/api/system.idisposable).) |
| | [Equals](https://docs.microsoft.com/dotnet/api/system.iequatable-1.equals#System_IEquatable_1_Equals__0_) | Indicates whether the current object is equal to another object of the same type. (Inherited from [IEquatable](https://docs.microsoft.com/dotnet/api/system.iequatable-1) IWorkbookContext .) |

 Top See Also 
#### Reference
 Ranorex.Core.Data Namespace