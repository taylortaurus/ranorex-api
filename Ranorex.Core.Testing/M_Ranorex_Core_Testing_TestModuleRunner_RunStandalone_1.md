# TestModuleRunner.RunStandalone Method (ITestModule, String, Boolean, String, CaseInsensitiveString)

> **Summary:** Runs the specified module instance in a standalone context. For Ranorex internal use only.


| | TestModuleRunnerRunStandalone Method (ITestModule, String, Boolean, String, CaseInsensitiveString) |
|---|---|

 
> **Summary:** Runs the specified module instance in a standalone context. For Ranorex internal use only.
 Namespace: Ranorex.Core.Testing 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static int RunStandalone(
	ITestModule module,
	string reportFilename,
	bool generateReport,
	string standaloneModuleName,
	CaseInsensitiveString guid
)Public Shared Function RunStandalone ( 
	module As ITestModule,
	reportFilename As String,
	generateReport As Boolean,
	standaloneModuleName As String,
	guid As CaseInsensitiveString
) As Integer
```

 
#### Parameters
 module Type: Ranorex.Core.Testing ITestModule 
 The module instance. reportFilename Type: System String 
 The report filename. generateReport Type: System Boolean 
 if set to true , generate report. standaloneModuleName Type: System String 
 Name of the standalone module. guid Type: CaseInsensitiveString 
 The GUID of the standalone module. 
#### Return Value
 Type: Int32 
 An error code which can be used as a return value for command line execution (0 = Success, -1 = Failure). See Also 
#### Reference
 TestModuleRunner Class RunStandalone Overload Ranorex.Core.Testing Namespace