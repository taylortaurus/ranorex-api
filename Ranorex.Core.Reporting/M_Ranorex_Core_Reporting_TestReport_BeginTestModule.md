# TestReport.BeginTestModule Method

> **Summary:** Creates a new TestModuleActivity and pushes it on the ActivityStack.


| | TestReportBeginTestModule Method |
|---|---|

 
> **Summary:** Creates a new TestModuleActivity and pushes it on the [ActivityStack](T_Ranorex_Core_Reporting_ActivityStack.md).
 Namespace: Ranorex.Core.Reporting 
 Assembly: Ranorex.Core (in Ranorex.Core.dll) Version: 10.7.0+git.0745daae Syntax 
```csharp
C#VBCopypublic static void BeginTestModule(
	string testModuleName,
	int iterationIndex = 1,
	ActivityExecType executeType = ActivityExecType.Execute
)Public Shared Sub BeginTestModule ( 
	testModuleName As String,
	Optional iterationIndex As Integer = 1,
	Optional executeType As ActivityExecType = ActivityExecType.Execute
)
```

 
#### Parameters
 testModuleName Type: System String 
 The name of the test module. iterationIndex (Optional) Type: System Int32 
 The index of the iteration (starts at one by convention). executeType (Optional) Type: ActivityExecType 
 The ActivityExecType of this activity. Remarks If a test module is already on top of the stack, it is removed first (with default status). See Also 
#### Reference
 TestReport Class Ranorex.Core.Reporting Namespace