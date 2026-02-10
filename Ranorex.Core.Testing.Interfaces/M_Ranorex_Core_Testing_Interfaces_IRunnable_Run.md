# IRunnable.Run Method

> **Summary:** The execution method.


| | IRunnableRun Method |
|---|---|

 
> **Summary:** The execution method.
 Namespace: Ranorex.Core.Testing.Interfaces 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopyTestResult Run(
	DataContext parentDataContext,
	bool childSkip
)Function Run ( 
	parentDataContext As DataContext,
	childSkip As Boolean
) As TestResult
```

 
#### Parameters
 parentDataContext Type: Ranorex.Core.Data DataContext 
 The parent data context. childSkip Type: System Boolean 
 if set to true child node execution is skipped. 
#### Return Value
 Type: TestResult 
 TestResult. See Also 
#### Reference
 IRunnable Interface Ranorex.Core.Testing.Interfaces Namespace