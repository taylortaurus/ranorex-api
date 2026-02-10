# TestReport.CurrentTestContainerActivity Property

> **Summary:** Returns the Activity for the currently active 'test case' or 'smart folder'.


| | TestReportCurrentTestContainerActivity Property |
|---|---|

 
> **Summary:** Returns the Activity for the currently active 'test case' or 'smart folder'.
 Namespace: Ranorex.Core.Reporting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static ITestContainerActivity CurrentTestContainerActivity { get; }Public Shared ReadOnly Property CurrentTestContainerActivity As ITestContainerActivity
	Get
```

 
#### Property Value
 Type: ITestContainerActivity Remarks If called from a module at run time, this will be the first active ancestor 'test case' or 'smart folder'. See Also 
#### Reference
 TestReport Class Ranorex.Core.Reporting Namespace