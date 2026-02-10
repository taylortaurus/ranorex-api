# ExcelDataConnector.GetWorkbookContext Method

> **Summary:** This method is used internally to get a disposable workbook context. It is not intended for to be used in your code.


| | ExcelDataConnectorGetWorkbookContext Method |
|---|---|

 
> **Summary:** This method is used internally to get a disposable workbook context. It is not intended for to be used in your code.
 Namespace: Ranorex.Core.Data 
 Assembly: Ranorex.Plugin.Office (in Ranorex.Plugin.Office.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static IWorkbookContext GetWorkbookContext(
	string filename
)Public Shared Function GetWorkbookContext ( 
	filename As String
) As IWorkbookContext
```

 
#### Parameters
 filename Type: System String 
 The filename of the workbook. 
#### Return Value
 Type: IWorkbookContext 
 A disposable IWorkbookContext. Exceptions 
| Exception | Condition |
|---|---|
| [Exception](https://docs.microsoft.com/dotnet/api/system.exception) | Any exception thrown by excel. |

 See Also 
#### Reference
 ExcelDataConnector Class Ranorex.Core.Data Namespace