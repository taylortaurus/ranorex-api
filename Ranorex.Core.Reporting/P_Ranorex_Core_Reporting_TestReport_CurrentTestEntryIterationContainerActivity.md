# TestReport.CurrentTestEntryIterationContainerActivity Property

> **Summary:** Returns the ITestEntryIterationContainerActivity for the currently active activity run as an iteration.


| | TestReportCurrentTestEntryIterationContainerActivity Property |
|---|---|

 
> **Summary:** Returns the ITestEntryIterationContainerActivity for the currently active activity run as an iteration.
 Namespace: Ranorex.Core.Reporting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static ITestEntryIterationContainerActivity CurrentTestEntryIterationContainerActivity { get; }Public Shared ReadOnly Property CurrentTestEntryIterationContainerActivity As ITestEntryIterationContainerActivity
	Get
```

 
#### Property Value
 Type: ITestEntryIterationContainerActivity Remarks If called from a module at run time, this will be one of the following. -The iteration container of the current ITestContainerActivity if it is run with 'data rows' or has an iteration count greater than 1. -The iteration container of the current ITestModuleActivity if the module has an iteration count greater than 1. See Also 
#### Reference
 TestReport Class Ranorex.Core.Reporting Namespace