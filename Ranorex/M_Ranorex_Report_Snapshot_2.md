# Report.Snapshot Method (String, Element)

> **Summary:** Creates and stores a snapshot of the specified target element and adds a link to the snapshot to the report.


| | ReportSnapshot Method (String, Element) |
|---|---|

 
> **Summary:** Creates and stores a snapshot of the specified target element and adds a link to the snapshot to the report.
 Namespace: Ranorex 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void Snapshot(
	string message,
	Element target
)Public Shared Sub Snapshot ( 
	message As String,
	target As Element
)
```

 
#### Parameters
 message Type: System String 
 An optional message to log to the report. target Type: Ranorex.Core Element 
 The target element to create the snapshot of. Exceptions 
| Exception | Condition |
|---|---|
| [ArgumentNullException](https://docs.microsoft.com/dotnet/api/system.argumentnullexception) | If target is null . |

 See Also 
#### Reference
 Report Class Snapshot Overload Ranorex Namespace