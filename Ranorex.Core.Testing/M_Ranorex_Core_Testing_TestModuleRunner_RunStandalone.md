# TestModuleRunner.RunStandalone Method (ITestModule, String, Boolean)

> **Summary:** Runs the specified module instance in a standalone context and sets up reporting.


| | TestModuleRunnerRunStandalone Method (ITestModule, String, Boolean) |
|---|---|

 
> **Summary:** Runs the specified module instance in a standalone context and sets up reporting.
 Namespace: Ranorex.Core.Testing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static int RunStandalone(
	ITestModule module,
	string reportFilename,
	bool generateReport
)Public Shared Function RunStandalone ( 
	module As ITestModule,
	reportFilename As String,
	generateReport As Boolean
) As Integer
```

 
#### Parameters
 module Type: Ranorex.Core.Testing ITestModule 
 The module instance to run. reportFilename Type: System String 
 The report filename to use. generateReport Type: System Boolean 
 if set to true , generate the report file specified in 'filename'. 
#### Return Value
 Type: Int32 
 An error code which can be used as a return value for command line execution (0 = Success, -1 = Failure). See Also 
#### Reference
 TestModuleRunner Class RunStandalone Overload Ranorex.Core.Testing Namespace