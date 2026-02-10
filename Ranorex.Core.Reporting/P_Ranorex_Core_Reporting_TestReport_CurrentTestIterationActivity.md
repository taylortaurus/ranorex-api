# TestReport.CurrentTestIterationActivity Property

> **Summary:** Returns the active ITestIterableActivity of the currently active ITestEntryIterationContainerActivity.


| | TestReportCurrentTestIterationActivity Property |
|---|---|

 
> **Summary:** Returns the active ITestIterableActivity of the currently active ITestEntryIterationContainerActivity .
 Namespace: Ranorex.Core.Reporting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static ITestIterableActivity CurrentTestIterationActivity { get; }Public Shared ReadOnly Property CurrentTestIterationActivity As ITestIterableActivity
	Get
```

 
#### Property Value
 Type: ITestIterableActivity Remarks The ITestIterableActivity represents the report activity of an TestSuiteEntry run as an iteration. This is usually the current ITestContainerActivity but may also be ITestModuleActivity . See Also 
#### Reference
 TestReport Class Ranorex.Core.Reporting Namespace